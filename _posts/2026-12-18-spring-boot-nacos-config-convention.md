---
layout: post
title: Spring Boot 多环境配置收归 Nacos 实践
slug: spring-boot-nacos-config-convention
categories: [Spring]
description: 梳理多环境配置全部收归 Nacos 的目录结构与切换约定，记录本地联调防抢消息、多模块防屏蔽，以及去掉 optional 后的实测行为与启动时校验
keywords: Spring Boot, Nacos, 多环境配置, optional, Active Profiles
---

以前每个环境都有一份 `application-*.yml`，`local` 和 `dev` 的配置各不相同，各环境 Nacos 上的配置也有差异。改一项配置，要在好几处同步，很容易漏改或改岔。本地想在 `local` 和 `dev` 之间切换联调，还得手动改文件，联调完再改回去，有时就把临时修改一起提交进了 Git。另外还有个顾虑：Nacos 漏配某一项后，应用会不会用上 Jar 包里残留的本地或测试环境配置。

现在所有环境的业务配置统一放在 Nacos，包内只保留公共底座和各环境的 Nacos 入口。启动命令与配置优先级见前一篇 [Spring Boot 容器化启动命令与配置优先级笔记]({{ site.url }}/posts/spring-boot-k8s-nacos-config-priority/)，这篇记录配置文件怎么拆、本地怎么切换环境，以及去掉 `optional:` 后的实测表现。

> 本文配置与实测基于 `Spring Boot 3.2.12`、`spring-cloud-starter-alibaba-nacos-config 2023.0.3.3`（使用 `spring.config.import` 机制），并在依赖中手动覆盖了 `nacos-client 3.0.2`（Starter 默认带的是 `2.4.2`）。不同小版本在异常处理和快照回退上可能有差异，请以实际使用的版本实测为准。

# 一、目录结构与配置模板

只在启动模块的 `src/main/resources/` 下保留一套极简配置文件。Spring Cloud 2023.x 默认不再启用旧版的 `bootstrap.yml`（没引入 `spring-cloud-starter-bootstrap` 时不会加载），遗留文件可以顺手清理掉：

```text
demo-start/src/main/resources/
├── application.yml        # 极简底座：应用名、端口、默认 local
├── application-local.yml  # Nacos 入口（local 命名空间）
├── application-dev.yml    # Nacos 入口（dev 命名空间）
├── application-test.yml   # Nacos 入口（test 命名空间）
└── application-prod.yml   # Nacos 入口（prod 命名空间）
```

## 1. `application.yml`：只放底座，不放环境配置

```yaml
# 示意，非生产完整实现
server:
  port: 8080

spring:
  application:
    name: demo-app
  profiles:
    # Spring Boot 原生已支持 SPRING_PROFILES_ACTIVE 环境变量，这里写成占位符，是为了明确表达“默认使用 local”
    active: ${SPRING_PROFILES_ACTIVE:local}
```

包内的 `application.yml` 不含任何环境的数据库、Redis、MQ 地址和账密，也不含业务 `DEBUG` 日志级别，所以 Nacos 漏配时，应用不会回退到本地或测试环境的配置。本地忘了选 Profile，最多是连到 `local` 的 Nacos，影响不大。但生产启动脚本必须显式传入 `--spring.profiles.active`，否则漏传时会回退到 `local`。

## 2. `application-{env}.yml`：只写 Nacos 入口

`local`、`dev`、`test`、`prod` 采用同一套结构，统一拉取固定的 DataId（如 `demo-app.yaml`），通过不同的 Nacos `namespace` 或集群地址来隔离环境 [2]：

```yaml
# application-prod.yml（示意，非生产完整实现；local / dev / test 结构一致）
spring:
  config:
    # DataId 已包含 .yaml 后缀，无需再单独配置 file-extension
    import: nacos:${NACOS_DATA_ID:demo-app.yaml}
  cloud:
    nacos:
      config:
        server-addr: ${NACOS_SERVER_ADDR:nacos.internal:8848}
        namespace: ${NACOS_NAMESPACE:order-ns}
        username: ${NACOS_USERNAME}
        password: ${NACOS_PASSWORD}
        group: ${NACOS_GROUP:DEFAULT_GROUP}
```

本地想连 `local` 还是 `dev`，不用再改任何 YAML 文件，在 IDEA 启动配置的 `Active profiles` 里填对应的环境名即可。容器环境则由启动脚本里的 `--spring.profiles.active=...` 决定。

## 3. 占位符要不要写默认值

写默认值（如 `${NACOS_NAMESPACE:order-ns}`）的好处是，容器平台误把 `-DNACOS_NAMESPACE` 拼成了 `-DNACOS-NAMESPACE`，或者本地漏配了环境变量，应用仍能靠默认值正常启动。代价是，想临时切到另一个命名空间时，如果参数名拼错了，不会有任何报错，用的还是默认值（具体匹配机制见前一篇 [配置优先级笔记]({{ site.url }}/posts/spring-boot-k8s-nacos-config-priority/)）。

不写默认值（如 `${NACOS_PASSWORD}`）则相反：变量漏传时占位符无法解析，应用在启动阶段就会失败，真实密码也不会以明文进入 Git。

我的做法是：`local` / `dev` 的地址和命名空间可以写默认值图省事，线上由容器平台注入覆盖；共享测试环境和生产环境的账号密码不写默认值（至少 `password` 不要写，只有本机独立的 Demo 可以例外）。线上通过容器环境变量或 K8s Secret 注入，本地在 IDEA 的环境变量里配置。

# 二、本地连共享环境联调要注意什么

把 IDEA 的 `Active profiles` 改成 `dev`，本地拉到的配置就和 `dev` 环境完全一样，包括服务注册、MQ 消费组和定时任务。如果这时 `dev` 的 Pod 还在运行，会遇到几个问题。

第一个是服务发现。如果项目同时用了 Nacos 做注册中心，本地实例启动后会和 `dev` 的 Pod 注册在同一个服务名下。上游通过服务名调用时，请求会被负载均衡分流到 Pod 上，不一定落到本地断点；如果走的是 K8s 入口域名，流量则直接进 Pod，根本不会到本地。

第二个是 MQ。本地和 Pod 在同一个消费组里，监听同一个 Topic 时消息会被两边分着消费。我们项目的消费是顺序执行的，不会重复消费，也没有报异常，但调接口触发消息后，一部分消息会被远端 Pod 拿走导致本地断点进不来，或者一部分消息被本地拿走导致 Pod 这边收不到。不知道这一点的话，排查时会觉得消息莫名其妙丢了一部分。

如果定时任务没有做分布式协调，本地和远端也会同时触发。

处理办法有这几个：

- 远端实例如果只是自己的联调环境，启动本地之前先停掉，调完再恢复；
- 临时连多人共用的 `dev` 排查问题时，别停公共 Pod；如果项目提供了配置开关，就在 IDEA 启动参数里用 `-D` 关掉本地的服务注册、MQ 消费和定时任务，查完立刻停掉本地进程；
- 确实需要调试消费逻辑时，使用独立的测试 Topic 和消费组。不要在同一个 Topic 上另起一个消费组，新消费组会收到同一条消息的副本，每条消息会被本地和远端各处理一遍，如果消费逻辑不是幂等的，就可能产生重复的副作用。

# 三、多模块项目只在启动模块放配置文件

多模块工程（如 `demo-web`、`demo-service`、`demo-start`）里，如果多个模块下都有 `application.yml`，打成 Fat Jar 后，一个会落在 `BOOT-INF/classes/`，其余的会被打进 `BOOT-INF/lib/*.jar` 里。

Spring Boot 加载 `classpath:/application.yml` 时调用的是 `getResource`，只会取 classpath 上命中的第一个文件，其余同名文件会被直接屏蔽，不会自动合并。Fat Jar 里 `BOOT-INF/classes/` 排在 `BOOT-INF/lib/` 前面，所以通常是启动模块胜出。但本地 IDE 和打成 Jar 之后，classpath 的顺序可能不一样，也就可能出现这种情况：删掉一处配置后，另一个模块里的同名文件顶上来生效。

所以约定整个工程只在启动模块保留唯一一套 `application*.yml`，其他业务模块一律不放配置文件。

# 四、`optional:nacos:` 要不要去掉（附实测与应对办法）

一开始我不太理解 `optional:` 有什么用。`optional:` 是 Spring Boot 原生的导入前缀，表示这个配置源不存在时，不终止启动 [1]。搜了一圈，我的理解是：生产环境强依赖 Nacos，去掉 `optional:` 之后，连不上 Nacos 就能快速失败，能第一时间发现配置异常；本地或离线测试想脱离 Nacos 启动时，再加上它。

但自己实测之后，发现并不是这样。在 `Spring Boot 3.2.12` + `spring-cloud-starter-alibaba-nacos-config 2023.0.3.3` + `nacos-client 3.0.2` 下，我先移走了用户目录下的 `nacos` 本地快照目录，然后实测了四组场景：

| 场景 | 能否启动 | 关键日志与实际表现 |
| :--- | :--- | :--- |
| DataId 不存在（不带 `optional:`，无快照） | 导入阶段不退出，后续因缺数据源 URL 启动失败 | `NacosConfigDataLoader` 只打了一条 `WARN`：`config[dataId=demo-app-missing.yaml, ...] is empty`，进程继续初始化，直到 Hikari 报缺少 `url` |
| 端口写错（不带 `optional:`，无快照） | 同上（完全断网未实测，根据源码判断走同一路径） | 同样只打 `is empty` 的 `WARN`，导入阶段不报错，继续往下启动 |
| 鉴权失败 / 密码写错（不带 `optional:`） | 在 Nacos 导入阶段直接退出 | 控制台报 `APPLICATION FAILED TO START`，提示 `Config data resource ... does not exist`（这是 Spring 对导入异常的固定文案，并不代表 DataId 不存在） |
| 鉴权失败 / 密码写错（带 `optional:nacos:` 对照） | 导入阶段跳过错误继续启动，后续因缺数据源 URL 失败 | 日志打出 `NacosException: http error, code=403` 和 `Error getting properties from nacos`（`optional=true`），Tomcat 照常初始化 |

对照 `nacos-client 3.0.2` 的 `NacosConfigService.getConfigInner`、`ClientWorker.queryConfigInner`，以及 `spring-alibaba-nacos-config 2023.0.3.3` 的 `NacosConfigDataLoader` 源码，几种情况的处理路径如下：

```text
DataId 不存在 (CONFIG_NOT_FOUND) ──► 清空快照，返回空内容 null ────┐
                                                                   ▼
连不上 / 端口错误 ──► 客户端接住异常 ──► 查本地快照 ──► 无快照返回 null ──► 打 WARN (is empty) ──► 继续启动

鉴权失败 (NO_RIGHT) ──► 原样抛出异常 ──► 不带 optional: ──► 导入阶段直接退出
                                     └─ 带 optional:   ──► 记日志跳过，继续启动
```

前两条路径的区别在于：`CONFIG_NOT_FOUND` 是服务端正常响应，只是没有这份配置，所以直接返回空内容；端口写错或断网，则是客户端先接住了网络异常，再去回退查本地快照。

所以去掉 `optional:` 之后，密码错误会在导入阶段直接阻止启动，但 DataId 不存在，或者网络不可达且没有本地快照时，客户端只是返回 `null`，导入阶段照样往下走。其他异常场景本文没有实测。

漏配也分两种：DataId 不存在，是整份配置都没拿到；配置项漏配，是配置文件正常加载了，但少了某个 Key。这两种在导入阶段都拦不住，要靠应用启动时的校验来发现。

## 包内不留环境配置还不够，关键配置要在启动时校验

包内不放环境配置，只能保证一件事：Nacos 拉不到配置时，不会用上旧的本地或测试配置。但这不代表应用一定会启动失败。数据源缺 `url` 确实会报错，下面几种情况却照样能启动：

- Redis 没配 `host`：默认连 `localhost:6379`，而且是懒连接，启动时不会真去连，所以不报错；
- classpath 里有 H2 等嵌入式数据库：没配 `url` 时，数据源可能自动配成内存库，不会报缺少 `url`；
- 网关、纯 MQ 消费者这类没有数据源的服务：配置全空也能正常启动。

这几种情况下，配置没拉到，应用却正常启动了，等到真正用到时才出问题。想让它在启动时就失败，可以引入 `spring-boot-starter-validation`，把只存在于 Nacos 里的核心配置项做成必填校验。配置类需要注册成 Bean，可以用 `@Component`、`@EnableConfigurationProperties` 或 `@ConfigurationPropertiesScan`：

```java
// 示意，非生产完整实现（需引入 spring-boot-starter-validation 并确保该类注册为 Bean）
@Component
@Validated
@ConfigurationProperties(prefix = "demo.core")
public class DemoCoreProperties {

    @NotBlank(message = "缺少核心配置 demo.core.tenant，请检查 Nacos DataId 与命名空间")
    private String tenant;

    // getter / setter 略
}
```

这个校验也有局限：`@NotBlank` 只能检查“有没有值”，看不出连的是不是目标环境，也发现不了用的是过期的本地快照。

> **本地快照提醒**：`nacos-client` 默认会把拉取过的配置缓存到用户目录的 `nacos/config` 下。连不上 Nacos 时，客户端会先读这份旧快照，应用照常启动。所以测试“Nacos 不可达”之前，记得先移走快照目录。如果容器把这个目录挂在了持久卷上，网络故障时，线上实例也可能读到过期配置。

# 小结

各环境的业务配置统一放在 Nacos，启动模块只保留极简的公共底座和各环境的连接入口，生产环境显式指定 Profile。本地切换环境只需要改 Active Profiles；连远端环境联调时注意别和集群里的 Pod 互相抢流量和消息（独享环境先停远端 Pod，多人共用环境通过开关关掉本地消费和定时任务）。

我原本以为去掉 `optional:` 就能在连不上 Nacos 时快速失败，实测下来，它只能拦住鉴权失败这一类导入异常。要避免“配置没拉到、应用却启动了”，还得靠两件事：包内不留环境配置，再给关键配置加启动时校验。

# 参考资料

- [1] [Spring Boot Reference — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)（`spring.config.import`、`optional:` 语义与 Profile 文件加载规则）
- [2] [Spring Cloud Alibaba Wiki — Nacos Config](https://sca.aliyun.com/docs/2023/user-guide/nacos/quick-start/)（Nacos `spring.config.import` 导入方式与配置项说明）
