---
layout: post
title: Nacos 删除配置后，@ConfigurationProperties 为什么还是旧值？
slug: nacos-delete-key-configuration-properties-stale-value
categories: [Spring]
description: 清理 Nacos 废弃配置后发现 @ConfigurationProperties 日志仍打印旧值，重启才变 null；结合 ConfigurationPropertiesRebinder 与 JavaBeanBinder 源码拆解刷新与原地重绑机制
keywords: Spring Boot, Spring Cloud, Nacos, ConfigurationProperties, ConfigurationPropertiesRebinder, 热更新
---

清理 Nacos 配置时，删掉了几个已经不再使用的配置项。发布后，配置类里 `@PostConstruct` 的日志重新打印了出来，但被删掉的配置项依然是原来的值。重启应用后，这几个字段才变成 `null`。

之前修改 Nacos 配置时，不重启应用就能生效，为什么删除配置却不行？顺着 Spring Cloud 和 Spring Boot 的配置刷新链路看了一遍源码，问题出在「原地重绑」和「缺失属性跳过 setter」这两个环节。

> 本文源码分析基于 `Spring Boot 3.2.12`、`Spring Cloud Context 4.1.4`（`Spring Cloud 2023.0.3`）与 `spring-cloud-starter-alibaba-nacos-config 2023.0.3.3`（使用 `spring.config.import` 机制），讨论的是常见的 setter 绑定方式，不涉及 `record` 等构造器绑定配置类。不同小版本在刷新实现上可能有差异，请以所用版本源码与实测为准。

# 一、Nacos 如何动态刷新配置

在 Nacos 控制台点击发布后，客户端监听到配置变更，会通过 Spring Cloud 的事件机制触发容器刷新 [1][3]：

```text
Nacos 控制台发布变更
  └─> Nacos 客户端收到配置变更，Spring Cloud Alibaba 发布 RefreshEvent
        └─> RefreshEventListener -> ContextRefresher.refresh()
              ├─ 1. refreshEnvironment()：拉取最新配置更新 Environment，发布 EnvironmentChangeEvent
              │       └─> ConfigurationPropertiesRebinder.rebind()：重绑 @ConfigurationProperties Bean
              │             └─> 重新执行初始化流程，触发 @PostConstruct
              └─ 2. scope.refreshAll()：销毁 @RefreshScope 缓存的目标实例，下次访问时重建
```

从这条链路可以顺带看清两个日常容易疑惑的现象：

1. **为什么修改配置能自动生效**：虽然配置类没有加 `@RefreshScope`，但 Spring Cloud Commons 默认注册了 `ConfigurationPropertiesRebinder`，只要 `EnvironmentChangeEvent` 发布，它就会把容器里收集到的普通 `@ConfigurationProperties` Bean 重新绑定一遍。
2. **为什么改了其他配置也会重打日志**：默认情况下，Spring Cloud 不会按变更的 Key 筛选配置类，而是遍历收集到的普通 `@ConfigurationProperties` Bean 逐个重绑（`@RefreshScope` 和明确排除的不可刷新类除外），所以改了无关配置，这个类的 `@PostConstruct` 也会重新执行。这也是建议把配置属性和业务组件拆开的原因：比如线程池参数放在 `@ConfigurationProperties` 配置类里，线程池本身交给普通 `@Component` 负责初始化，避免配置刷新时重复重建资源。

# 二、为什么删除配置后还是旧值

用一个订单通知配置类来对照整个过程：

```java
// 示意，非生产完整实现
@Slf4j
@Component
@ConfigurationProperties(prefix = "order.notify")
public class OrderNotifyProperties {

    private String channel;
    private Integer retryCount = 3;

    @PostConstruct
    public void logConfig() {
        log.info("OrderNotifyProperties loaded: channel={}, retryCount={}", channel, retryCount);
    }

    // getter / setter 略
}
```

假设 `order.notify.channel` 和 `order.notify.retry-count` 只存在于 Nacos，其他配置源中没有同名配置。应用启动时，Nacos 里配了 `sms` 和 `5`，此时内存里的对象字段就是 `sms` 和 `5`。随后在 Nacos 删掉这两行并发布，虽然 `Environment` 里已经查不到这两个 Key，日志打出来的却依然是 `channel=sms, retryCount=5`。

原因分两步。

## 重新绑定没有创建新对象

看 `ConfigurationPropertiesRebinder.rebind(String name, ApplicationContext appContext)` 的核心逻辑（`spring-cloud-context 4.1.4`）：

```java
// 省略代理对象解包、过滤条件及异常处理
Object bean = appContext.getBean(name);
appContext.getAutowireCapableBeanFactory().destroyBean(bean);
appContext.getAutowireCapableBeanFactory().initializeBean(bean, name);
```

最关键的一点是：**整个过程拿的是容器里原来的同一个单例对象，没有新建实例。**

- `destroyBean(bean)` 只会执行 Bean 的销毁生命周期回调（如 `@PreDestroy`、`DisposableBean`），不会把对象的成员变量清零。
- `initializeBean(bean, name)` 在这个旧对象上重新走一遍初始化阶段：`ConfigurationPropertiesBindingPostProcessor`（`PriorityOrdered`）先触发属性绑定，接着 `@PostConstruct` 再次执行。

因为对象没有重建，Java 字段的初始化表达式（如 `retryCount = 3`）不会重新执行，旧值全部留在原对象里。

## 删除配置不会主动清空字段

紧接着，`ConfigurationPropertiesBindingPostProcessor` 调用 Spring Boot 的 `Binder`，对普通 JavaBean 走到 `JavaBeanBinder.bind(...)`（`spring-boot 3.2.12`）：

```java
// 省略属性名、类型、注解读取及无 setter 时的异常校验
Object bound = propertyBinder.bindProperty(propertyName,
        Bindable.of(type).withSuppliedValue(value).withAnnotations(annotations));
if (bound == null) {
    return false;
}
if (property.isSettable()) {
    property.setValue(beanSupplier, bound);
}
```

逻辑很直白：

- **修改配置**（如把 `channel` 改成 `email`）：`bindProperty` 从 `Environment` 查到新值，进入 `property.setValue(...)` 调用 `setChannel("email")`，旧值被覆盖。
- **删除配置**：所有配置源都查不到 `order.notify.channel` 时，`bindProperty` 返回 `null`，方法直接 `return false`，不会调用 `setChannel(null)`。

`retryCount` 也是一样的道理：Nacos 删掉 `retry-count` 后，既不会变成 `null`，也不会恢复成代码里写的默认值 `3`，继续保留旧值 `5`。随后 `@PostConstruct` 执行，自然把旧对象里残留的旧值原样打印出来。

## 为什么重启后变成了 `null`

重启应用后，Spring 重新实例化 `OrderNotifyProperties`，Java 按类定义初始化字段：`channel` 为 `null`，`retryCount` 为 `3`。此时所有配置源里都没有这两个 Key，`JavaBeanBinder` 同样跳过 setter，字段也就保持了初始状态。

如果本地 `application.yml` 中还存在同名配置，删除 Nacos 配置后，Spring 会按配置源优先级重新绑定本地值（层级顺序见前一篇 [Spring Boot 容器化启动命令与配置优先级笔记]({{ site.url }}/posts/spring-boot-k8s-nacos-config-priority/) [2]）。Java 字段声明的默认值则不同，它只在对象创建时初始化，不属于 Spring 的配置源，无法参与这次回退。

## 集合类型的处理

如果配置字段是 `Map` 或 `List`，删除条目时的表现也有差别。以 `Spring Boot 3.2.12` 为例，`MapBinder` 合并新旧数据时直接调用 `putAll()`，没有先清空旧 `Map`；因此，即使只在配置中删掉某一个条目、保留其他条目，应用内存里的 `Map` 中仍然会有这个已删除的条目。`CollectionBinder` 对 `List` 则是先 `clear()` 再写入，只要剩余元素还能正常绑定，已删除的元素就不会保留。

如果把整个 `Map` 或 `List` 配置全部删掉，且其他配置源里也没有同名配置，两者在重绑时都会返回 `null` 并跳过 setter，同样会保留原来的内容。

# 三、删除配置后需要重启吗

看删除的是哪一类配置，分三种情况处理即可：

- **已废弃且没有业务代码读取的配置**：不需要专门重启，留在内存里不影响运行，随下次正常发版清理即可。
- **仍在使用的配置，需要恢复成某个指定值**：不要依赖“删掉 Key 触发回退”，直接在 Nacos 里显式改成目标值并发布，让 `JavaBeanBinder` 正常调用 setter 覆盖旧值。
- **需要在删除配置后恢复初始值**：可以给配置类加上 `@RefreshScope` [1]。加了之后，`ConfigurationPropertiesBeans` 会跳过这个类，不再走原地重绑；配置刷新时，`RefreshScope.refreshAll()` 会清除缓存的旧目标实例，下次访问这个 Bean 的方法时再重新创建并从头绑定。如果其他配置源中也没有同名配置，字段就会恢复到对象创建时的初始状态（如 `channel` 为 `null`，`retryCount` 为 `3`）。由于重建发生在下次访问时，`@PostConstruct` 也会延迟到下次调用时执行。

# 小结

`@ConfigurationProperties` 默认的动态刷新是在原对象上重新绑定属性：修改配置时，setter 会覆盖旧值；删除配置后，如果其他配置源也没有对应值，setter 就不会执行。重启应用重新创建对象后，字段才会回到初始状态。

# 参考资料

- [1] [Spring Cloud Commons Reference — Refresh Scope & Configuration Properties](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/application-context-services.html)（`RefreshScope`、`EnvironmentChangeEvent` 与 `@ConfigurationProperties` 重绑机制）
- [2] [Spring Boot Reference — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)（外部化配置源层级与属性绑定规则）
- [3] [Spring Cloud Alibaba Wiki — Nacos Config](https://sca.aliyun.com/docs/2023/user-guide/nacos/quick-start/)（Nacos 配置导入与动态刷新说明）
