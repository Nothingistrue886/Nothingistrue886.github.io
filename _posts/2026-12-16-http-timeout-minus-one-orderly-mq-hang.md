---
layout: post
title: 超时配成 -1，一条顺序消费队列是如何静默卡死的
slug: http-timeout-minus-one-orderly-mq-hang
categories: [架构与网络]
description: 复盘单分区顺序消费停滞且零报错的排查过程，拆解 RestClient 超时设成 -1 如何清空默认值退回无限等待、顺序消费锁的放大效应，以及 WebClient 默认超时盲区
keywords: HTTP 超时, socketTimeout, RocketMQ, 顺序消费, Elasticsearch, WebClient
---

订单索引同步服务 `demo-order-sync` 的 `ORDER_EVENT_TOPIC` 出现单分区堆积：8 条队列里 7 条正常，唯独 `Queue 3` 消费位点停滞了一天多，积压了几千条消息。同一实例上其他队列照常运转，业务日志和错误日志里一条 `ERROR` 也没有，Pod 也没重启。

追下来，根因是两件事叠加：Elasticsearch 客户端回调里把超时写成了 `-1`，清空了框架默认超时并退回成无限等待；加上消费端启用了 `ORDERLY` 顺序消费，一次在途网络闪断把整条队列锁死了。

> 本文结论基于 `Java 21`、`Spring Boot 3.2.x`、`Elasticsearch Java Client 8.10.x / 8.11.x`（底层 `elasticsearch-rest-client` 使用 Apache `HttpAsyncClient` 与 `RequestConfig`）、`rocketmq-spring-boot-starter 2.3.x` 与 `Spring WebClient`（Reactor Netty `HttpClient`）。不同版本默认值和实现可能有差异，以实际依赖版本为准。

## 排查过程

`demo-order-sync` 按 `orderId` 分区顺序消费 `ORDER_EVENT_TOPIC`，每条消息依次查 Elasticsearch 快照、调下游 HTTP 接口、写 MySQL。因为出问题的 Pod 上还有其他队列在正常消费，没有贸然重启，先从位点停滞时刻的日志入手，两条时间点对得上的记录很快缩小了范围：

1. 处理 `Queue 3` 的消费线程在打完一行查询 Elasticsearch 的日志后，彻底断了后续——没有返回、没有耗时、也没有任何异常栈；
2. 就在不到 1 秒后，同一个 Pod 的另一条线程报了 MySQL `Communications link failure`。

第二条报错印证了这个 Pod 在那一秒刚经历过一次瞬时网络闪断。MySQL 连接有超时和断连检测，立刻报错恢复了；同一秒停在 Elasticsearch 查询上的那条线程，却再也没动过。顺着查询代码往下查，才看到客户端把超时全写成了 `-1`。明确不是毒消息或业务死循环后，配合运维重建持有该队列的 Pod 释放连接和队列锁，积压几分钟内就消化完了。

这次因为 ES 查询前后刚好有日志，又有同秒的 MySQL 报错交叉印证，靠日志和代码就把根因锁死了，所以重启前没有进容器抓线程栈。复盘下来，如果下次卡在没打日志的位置，重启前还是值得先留一份线程栈（`jcmd` / `jstack`）再删 Pod，免得现场随进程一起丢失。

## 为什么设成 `-1` 会变成无限等待

翻出出问题的客户端工厂代码，核心就这几行：

```java
// 示意，非生产完整实现（错误写法：回调里写 -1 会抹掉 ES 自带的默认超时）
RestClient restClient = RestClient.builder(new HttpHost("es.internal", 9200, "http"))
        .setRequestConfigCallback(builder -> builder
                .setConnectTimeout(-1)
                .setSocketTimeout(-1)
                .setConnectionRequestTimeout(-1))
        .build();
```

这里有个很容易看错的细节：`RestClientBuilder` 原本已经自带了默认超时（建连 1 秒、Socket 30 秒），在调用自定义回调之前就已经设好 [2]。

而在 Apache HttpClient 的 `RequestConfig` 里，`0` 才表示无限等待，`-1` 的语义是“未定义，沿用底层默认” [1]。回调里显式写上 `-1`，等于亲手把 ES 客户端自带的 `1s / 30s` 默认超时清空了，运行时退回到底层 `HttpAsyncClient` 的默认配置：

```text
RestClientBuilder 预设 (connect=1s, socket=30s)
  │
  ▼  setRequestConfigCallback 里覆盖成 -1
退回 HttpAsyncClient 底层默认 (IOReactorConfig.DEFAULT)
  ├─ socketTimeout = -1            ──► MainClientExec 跳过设置，沿用 soTimeout = 0 (不判超时)
  ├─ connectTimeout = -1           ──► 不覆盖 SessionRequest，沿用 0 (仅靠内核 TCP 重传)
  └─ connectionRequestTimeout = -1 ──► 折算为 0，LeaseRequest deadline = Long.MAX_VALUE
```

瞬时网络闪断发生时，已发往 ES 的请求刚好在途，对端或中间网络断开了连接但本端没收到 `FIN` / `RST`（TCP 半开连接）。在 `soTimeout = 0` 下，异步 I/O 线程既收不到响应也不会触发超时回调，上层同步等待结果的线程就会永远阻塞在 `CountDownLatch.await()` 上。

### 这种事概率大吗

单看某一次请求，概率确实很小——必须刚好撞上“请求已发出在等回包”和“链路静默断开且无 FIN/RST”同时发生。

但线上环境长期运行，云网络瞬时抖动、NAT/conntrack 表项回收、负载均衡切换、ES 节点重启或长 GC 隔三差五就会出现，早晚会撞上一次。真正要命的不是概率大小，而是**撞上之后它永远不会自愈**。

### 三个超时分别管哪一段

一次 HTTP 调用分三段，缺哪一段都可能卡死：

```text
发起请求 ──► [从连接池借连接] ──► [TCP 建连] ──► [发请求并等响应包]
             connectionRequest      connect            socket
```

| 参数 | 负责阶段 | 配成 `-1` 或 `0` 的后果 |
| :--- | :--- | :--- |
| `connectionRequestTimeout` | 从本地连接池借连接 | 下游慢查询打满连接池后，后续线程永久卡在借连接 |
| `connectTimeout` | TCP 三次握手 | 目标不可达或丢包时，建连阶段长时间挂起 |
| `socketTimeout` | 两次数据包之间的最大间隔 | 半开连接或服务端卡顿，读响应永久阻塞且无报错 |

**解决办法**：去掉回调里的 `-1`，给三段全部设上明确的有限值（下面数值为普通内网查询的示意配置，按自己接口 P99 耗时调整即可）：

```java
// 示意，非生产完整实现（推荐写法：三段超时全部设有限上界）
RestClient restClient = RestClient.builder(new HttpHost("es.internal", 9200, "http"))
        .setRequestConfigCallback(builder -> builder
                .setConnectTimeout(2_000)            // 建连超时 2 秒
                .setSocketTimeout(15_000)            // 读超时 15 秒
                .setConnectionRequestTimeout(5_000)) // 借连接超时 5 秒
        .build();
```

另外需要留意：`socketTimeout` 管的是**相邻两个数据包之间的空闲间隔**，不是整次请求的总墙钟时长；如果对端缓慢持续滴答回包，单靠它拦不住，不过对普通 ES JSON 检索已经够用。

## 为什么卡一条消息会锁死整条队列

如果是并发消费（`CONCURRENTLY`），一个消费线程卡死了，同进程线程池里其余线程还能继续拉取和消费同一队列的后续消息，甚至很难立刻察觉。

但这里用的是顺序消费（`ORDERLY`）。RocketMQ 的 `ConsumeMessageOrderlyService` 为了保证同队列消息严格串行，在消费前会先抢 Broker 端队锁，再拿消费端本地的 `MessageQueueLock` [4]：

```text
Queue 3: [M1] [M2] [M3] [M4] ...
           │
           ▼ 线程 1 拿到 Queue 3 本地锁，卡死在 ES search()
           ╳ 锁永不释放 ──► 同队列后续所有订单消息全部排队积压
```

8 条队列里约 1/8 的全站订单都会 Hash 到 `Queue 3`。一条消息在无超时调用里挂死，本地锁不释放，这一整个分区的流量就被锁死到人工重启为止。

**解决办法**：

- 顺序消费链路里的所有外部 I/O（ES、DB、HTTP、分布式锁）都必须有明确超时上界；
- 监控告警必须做到**单队列粒度**的 Lag 或位点停滞检测，只盯 Topic 总积压，单分区卡死在早期很容易被大盘淹没；
- 另外检查一下消费入口的反序列化逻辑：如果对坏消息没做 `try-catch` 兜底日志并跳过/转死信，顺序消费的无限重试同样会把整条队列堵死。

## WebClient 默认也没有响应超时

顺着这条顺序消费链路往后看，下游 HTTP 调用用的是 `Spring WebClient`（底层 Reactor Netty `HttpClient`），没有显式配超时，末尾又直接用了无参 `.block()` 同步拿结果。按 Reactor Netty 文档，`responseTimeout` 默认本身就不设置，而补超时时也不能只补这一个 [3]：

1. `responseTimeout` 只在请求发出后生效，不管 TCP 建连；建连由 `ChannelOption.CONNECT_TIMEOUT_MILLIS` 单独控制（默认 30 秒，内网调用通常需要手动收窄）；
2. 流式 / SSE 响应每收到一个分片就会重置读超时，上游只要慢速滴答发包，就能拖出极长耗时；
3. 无参 `.block()` 本身没有总时长上限，一旦前面有阶段漏网，消费线程照样挂死。

**解决办法**：补齐建连超时、读写空闲超时，并在响应式链上加整次调用的总墙钟上限 `.timeout(Duration)`：

```java
// 示意，非生产完整实现（建连 + 响应/读写空闲 + 整次调用总超时）
HttpClient httpClient = HttpClient.create()
        .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 3_000)
        .responseTimeout(Duration.ofSeconds(10))
        .doOnConnected(conn -> conn
                .addHandlerLast(new ReadTimeoutHandler(10, TimeUnit.SECONDS))
                .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS)));

WebClient webClient = WebClient.builder()
        .clientConnector(new ReactorClientHttpConnector(httpClient))
        .build();

String body = webClient.post()
        .uri("https://nothingistrue886.github.io/api/v1/orders/check")
        .bodyValue(request)
        .retrieve()
        .bodyToMono(String.class)
        .timeout(Duration.ofSeconds(20)) // 兜住建连 + 传输 + 流式收包的总耗时
        .block();
```

## 小结

| 环节 | 容易漏掉的点 | 正确做法 |
| :--- | :--- | :--- |
| ES / Apache HttpClient | 回调里写 `-1` 清空了框架自带默认值 | 显式设置 `connect` / `socket` / `connectionRequest` 三个有限值 |
| WebClient (Reactor Netty) | 未显式配超时，末尾无参 `.block()` | 补 `CONNECT_TIMEOUT_MILLIS`、读写超时和 `.timeout(Duration)` 总上限 |
| 顺序消费入口 | 只看 Topic 总 Lag；反序列化无异常兜底 | 补单队列停滞告警；坏消息记日志跳过或转死信 |
| 线上卡死止血 | 重启前未留线程栈，遇无日志卡死时缺少现场 | 必要时先留一份线程栈再重启 Pod |

## 参考资料

- [1] [Apache HttpClient — RequestConfig Javadoc](https://hc.apache.org/httpcomponents-client-4.5.x/current/httpclient/apidocs/org/apache/http/client/config/RequestConfig.html)（`-1` 与 `0` 的超时语义说明）
- [2] [Elasticsearch Java API Client — Connecting & RestClient Configuration](https://www.elastic.co/guide/en/elasticsearch/client/java-api-client/8.11/connecting.html)（`RestClientBuilder` 默认超时与 `setRequestConfigCallback` 说明）
- [3] [Reactor Netty Reference Guide — HttpClient Timeout](https://projectreactor.io/docs/netty/release/reference/http-client.html#http-client-timeout)（`CONNECT_TIMEOUT_MILLIS`、`responseTimeout` 与 `ReadTimeoutHandler` 说明）
- [4] [Apache RocketMQ Documentation — FIFO / Orderly Message](https://rocketmq.apache.org/docs/featureBehavior/03fifomessage/)（顺序消息队列锁与串行消费机制）
