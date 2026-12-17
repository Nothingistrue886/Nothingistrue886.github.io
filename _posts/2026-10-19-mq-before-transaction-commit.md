---
layout: post
title: 事务还没提交，消息已经发出去了
slug: mq-before-transaction-commit
categories: [Spring]
description: 事务提交前发 MQ 会导致消费者查不到数据；拆清“发早了”与“提交后丢消息”两个问题，按 afterCommit、任务表补发到 Outbox 逐层解决
keywords: Spring, Transaction, MQ, afterCommit, Outbox
---

库存服务拿到「订单已创建」消息，按 `orderId` 去查库，有时查不到，过一会儿重试又有了。消息没丢，是发早了——发送发生在事务提交之前，消费者用的是别的数据库连接，只能看到已经提交的行。

顺着排查往下看，其实藏着两个不同的问题：

| 问题 | 解决办法 |
| :--- | :--- |
| 消费者查不到订单（发早了） | 放到 `afterCommit` 之后再发 |
| 提交后消息丢了（宕机、发送失败） | 同事务写任务表，定时扫描补发 |

> 本文示例基于 `Spring Boot 3.x`、MySQL `InnoDB`（`READ COMMITTED` / `REPEATABLE READ`）与 Kafka。

# 一、为什么会查不到

Spring 声明式事务在代理方法正常返回之后才提交，方法体里的 `send` 还在事务内部：

```text
OrderService.createOrder() 开始
     │
     ├── INSERT demo_order     （未提交，其他连接看不到）
     │
     ├── send(OrderCreated)    （消息已进 Broker，消费者可能立刻开始查库）
     │
     └── 方法返回 ──► commit    （此时订单才对其他会话可见）
```

在 `READ COMMITTED` 和 MySQL 默认的 `REPEATABLE READ` 下，其他连接都读不到未提交的数据。这和 [Spring事务失效]({{ site.url }}/posts/Spring-transaction-failure/) 不是一回事：那边是事务根本没开起来，这里是事务开着，但消息发早了。

```java
// 示意，非生产完整实现（错误写法：事务未提交就发消息）
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    @Transactional(rollbackFor = Exception.class)
    public Long createOrder(CreateOrderCommand cmd) {
        DemoOrder order = orderRepository.save(toEntity(cmd));
        // INSERT 还没提交，消费者可能已经按 orderId 去查库
        kafkaTemplate.send("demo.order.created", String.valueOf(order.getId()));
        return order.getId();
    }
}
```

消费者里睡 100ms 或失败就盲加重试，只是在赌提交什么时候完成，并没有解决时序问题。

# 二、第一层：提交后再发（`afterCommit`）

要解决“发早了”，用 `TransactionSynchronizationManager.registerSynchronization` 把发送挪到 `afterCommit` 回调里，确保数据库事务提交成功后再发消息 [1]：

```java
// 示意，非生产完整实现（提交后再发送）
@Service
public class OrderService {

    @Transactional(rollbackFor = Exception.class)
    public Long createOrder(CreateOrderCommand cmd) {
        DemoOrder order = orderRepository.save(toEntity(cmd));
        Long orderId = order.getId();

        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    try {
                        kafkaTemplate.send("demo.order.created", String.valueOf(orderId))
                            .whenComplete((res, ex) -> {
                                if (ex != null) {
                                    log.error("send OrderCreated failed, orderId={}", orderId, ex);
                                }
                            });
                    } catch (Exception e) {
                        log.error("send OrderCreated threw synchronously, orderId={}", orderId, e);
                    }
                }
            }
        );
        return orderId;
    }
}
```

进入 `afterCommit` 时订单已经提交，回调里既要用 `.whenComplete` 接住 Broker 端的异步失败，也要用 `try-catch` 接住 `send` 本身抛出的同步异常，只记日志不外抛，避免调用方误以为下单失败。在事务里发 Spring 事件、监听方法标 `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`，效果相同 [3]；使用编程式事务也可以在 `commit` 返回后再 `send`。

单库且消费者读主库时，这一层已经能解决“查不到”的问题，但它还有两个边界：

- **提交后可能丢消息**：事务提交完成、消息还没发出去时进程宕机，或者 Broker 短暂不可用导致发送失败，库里有订单但下游收不到消息。
- **消费者读从库**：即便主库提交后再发，主从复制延迟期间，读从库的消费者依然可能查不到（这类场景需读主库或配合短暂退避重试）。

# 三、第二层：任务表加定时补发

要进一步防丢消息，核心是把“待发送”这件事和业务数据写进**同一个本地事务**。表结构保留一张简单的任务表即可（如果业务很简单、不想多建表，也可以只在 `demo_order` 上加一列 `notify_status` 替代）：

```sql
-- 示意，非生产完整实现
CREATE TABLE demo_dispatch_task (
  id          BIGINT PRIMARY KEY AUTO_INCREMENT,
  biz_type    VARCHAR(32) NOT NULL,
  biz_id      BIGINT NOT NULL,
  status      TINYINT NOT NULL DEFAULT 0, -- 0 待发送  1 已发送
  retry_count INT NOT NULL DEFAULT 0,
  created_at  DATETIME NOT NULL,
  sent_at     DATETIME NULL,
  UNIQUE KEY uk_biz (biz_type, biz_id),
  KEY idx_status_created (status, created_at)
);
```

状态只留 `0 待发送` 和 `1 已发送`，失败次数直接用 `retry_count` 记录，避免多出一个容易漏扫的中间状态。热路径在 `afterCommit` 里发一次，漏网的由定时任务兜底补发：

```java
// 示意，非生产完整实现
@Service
public class OrderService {

    @Transactional(rollbackFor = Exception.class)
    public Long createOrder(CreateOrderCommand cmd) {
        DemoOrder order = orderRepository.save(toEntity(cmd));
        DemoDispatchTask task = taskRepository.save(
            DemoDispatchTask.pending("ORDER_CREATED", order.getId(), LocalDateTime.now()));

        Long taskId = task.getId();
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    dispatchService.trySendQuietly(taskId);
                }
            }
        );
        return order.getId();
    }
}

@Service
public class DispatchService {

    private static final int MAX_RETRY = 5;

    // 热路径与定时任务共用：吞掉异常，留给下次扫描重试
    public void trySendQuietly(Long taskId) {
        try {
            sendAndMarkSent(taskId);
        } catch (Exception e) {
            log.error("dispatch task failed, taskId={}", taskId, e);
        }
    }

    public void sendAndMarkSent(Long taskId) throws Exception {
        DemoDispatchTask task = taskRepository.findById(taskId).orElse(null);
        if (task == null || task.getStatus() == 1) {
            return;
        }
        try {
            // 同步等待 Broker 确认，确认成功后再改状态
            kafkaTemplate.send("demo.order.created", String.valueOf(task.getBizId()))
                    .get(5, TimeUnit.SECONDS);
            taskStatusService.markSent(taskId);
        } catch (Exception e) {
            taskStatusService.incrementRetry(taskId);
            throw e;
        }
    }

    // 定时任务：只扫创建超过 10 秒且未达重试上限的待发送任务，避开热路径正在发的那一瞬间
    // SELECT id FROM demo_dispatch_task
    // WHERE status = 0 AND retry_count < 5 AND created_at < :cutoff
    // LIMIT 100
    public void retryPendingTasks() {
        LocalDateTime cutoff = LocalDateTime.now().minusSeconds(10);
        for (Long taskId : taskRepository.findPendingTaskIds(MAX_RETRY, cutoff)) {
            trySendQuietly(taskId);
        }
    }
}
```

落地这套代码时，有三处边界不能省：

1. **以 Broker 确认为准，留意热路径延迟**：`kafkaTemplate.send(...)` 默认异步，必须等 `.get(timeout)` 返回或成功回调后再标记已发送，否则网络异常也会被误标成成功。注意 `afterCommit` 仍在原请求线程里执行，同步 `.get()` 会拖慢下单接口响应，对延迟敏感的链路可改用异步回调或交给独立线程池。
2. **改状态要用新事务**：进入 `afterCommit` 时外层事务刚结束、线程上的事务同步上下文还在，直接用默认传播行为可能不会再次提交 [1]。更新任务表时，要么把标了 `@Transactional(propagation = Propagation.REQUIRES_NEW)` 的方法放在另一个 Bean 里调用（如示例中的 `taskStatusService`，避开同类 `this.xxx()` 自调用导致代理不生效），要么直接用 `TransactionTemplate` 显式开启 `PROPAGATION_REQUIRES_NEW` 新事务。
3. **会重复发送，消费端必须做幂等**：如果消息已到达 Broker，但进程在 `markSent` 前宕机或改库失败，定时任务会把这条消息再发一次。消费端必须按业务唯一键去重（例如库存预留表对 `order_id` 建唯一索引），方案才算闭环；同时定时任务要设重试上限（如 `MAX_RETRY`），对 `status = 0 AND retry_count >= 5` 的记录另行巡检告警并人工介入，避免死循环。

如果业务量不大、下游结果也容易核对，还有一种更轻的兜底：不建任务表，定时扫创建超过 N 分钟、库存侧还没有预留记录的订单直接补偿；只是排查和核对不如显式任务表清楚。

# 四、第三层：什么时候升级到标准 Outbox

上面这套「同事务写任务表 + 定时补发」，本质上已经是业务定制版的 **Transactional Outbox** [2]——同样靠本地事务保证业务数据与待发记录的原子性，再由异步流程投递到 MQ。

区别只在通用程度：单个业务链路用专用任务表就够，表字段简单、改造小；当需要可靠投递的事件种类越来越多、不想每个业务都建一张任务表并各自维护定时任务时，再把它升级成通用的 `outbox` 表（统一存 `topic`、`event_type`、`payload`），并把投递拆给独立的 Relay 轮询进程，或用 Debezium / Canal 订阅数据库 binlog 统一发 MQ。

# 小结

遇到“发完消息查不到数据”，先检查是不是发在了事务提交之前，别急着在消费端靠 sleep 或盲加重试硬扛。从 `afterCommit` 起步，需要防丢再加任务表补发和消费端幂等，事件种类多了再演进成通用 Outbox，按阶段落地就够了。

# 参考资料

- [1] [Spring Framework Javadoc — TransactionSynchronization](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html)（`afterCommit` 的语义，以及回调里写库需开启新事务的说明）
- [2] Chris Richardson — [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [3] [Spring Framework Javadoc — TransactionalEventListener](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html)（默认阶段即为 `AFTER_COMMIT`）
