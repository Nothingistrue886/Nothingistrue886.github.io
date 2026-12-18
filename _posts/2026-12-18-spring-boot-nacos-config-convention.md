---
layout: post
title: Spring Boot 多环境配置收归 Nacos 实践
slug: spring-boot-nacos-config-convention
categories: [Spring]
description: 梳理多环境配置全部收归 Nacos 的目录结构与切换约定，记录本地联调防抢消息、多模块防屏蔽，以及去掉 optional 后的实测行为与启动期强校验
keywords: Spring Boot, Nacos, 多环境配置, optional, Active Profiles
---

以前每个 `application-*.yml` 里都各塞了一套数据源、Redis、MQ 和业务开关，本地想在 `local` 和 `dev` 之间切换联调时，总得手动改配置文件再改回去，稍不留神就把临时修改提交进了 Git；线上也一直担心 Nacos 漏配某一项后，静默回退到 Jar 包里残留的本地或测试环境配置。

现在所有环境的业务配置统一放在 Nacos，包内只保留公共底座和各环境的 Nacos 入口。启动命令与配置优先级见前一篇 [Spring Boot 容器化启动命令与配置优先级笔记]({{ site.url }}/posts/spring-boot-k8s-nacos-config-priority/)，这篇记录文件拆分、本地切换与去掉 `optional:` 后的实测表现。

> 本文配置与实测基于 `Spring Boot 3.2.12`、`spring-cloud-starter-alibaba-nacos-config 2023.0.3.3`（`spring.config.import` 机制），并在依赖中手动覆盖了 `nacos-client 3.0.2`（Starter 默认带的是 `2.4.2`）。不同小版本在异常处理与快照回退上可能有差异，以所用版本实测为准。

# 一、目录结构与配置模板

只在启动模块的 `src/main/resources/` 下保留一套极简配置文件。Spring Cloud 2023.x 默认不启用旧版的 `bootstrap.yml`（未引入 `spring-cloud-starter-bootstrap` 时不会加载），遗留文件也可以顺手清理：

```text
demo-start/src/main/resources/
├── application.yml        # 极简底座：应用名、端口、默认 local
├── application-local.yml  # Nacos 入口（local 命名空间）
├── application-dev.yml    # Nacos 入口（dev 命名空间）
├── application-test.yml   # Nacos 入口（test 命名空间）
└── application-prod.yml   # Nacos 入口（prod 命名空间）
```

## 1. `application.yml`：只留底座，不放环境配置

```yaml
# 示意，非生产完整实现
server:
  port: 8080

spring:
  application:
    name: demo-app
  profiles:
    # Spring Boot 原生已支持 SPRING_PROFILES_ACTIVE 环境变量，此处写成占位符是为了显式表达默认回退到 local
    active: ${SPRING_PROFILES_ACTIVE:local}
```

包内 `application.yml` 不含任何环境的数据库、Redis、MQ 地址、账密或业务 `DEBUG` 日志，因此不会发生「Nacos 漏配后回退到本地或测试环境配置」。本地忘了选 Profile 时会回退去连 `local` Nacos，后果可控；生产启动脚本仍必须显式传入 `--spring.profiles.active`，避免漏传时回退到 `local`。

## 2. `application-{env}.yml`：只做 Nacos 入口

`local`、`dev`、`test`、`prod` 采用同一套结构，统一拉取固定 DataId（如 `demo-app.yaml`），靠不同 Nacos `namespace` 或集群地址隔离环境 [2]：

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

平时本地想连 `local` 还是 `dev`，**不再改任何 YAML 文件内容**，直接在 IDEA 启动配置的 `Active profiles` 里填对应环境名即可；容器环境则由启动脚本的 `--spring.profiles.active=...` 决定。

## 3. 占位符要不要留默认值

- **留默认值**（如 `${NACOS_NAMESPACE:order-ns}`）：容器平台不小心把 `-DNACOS_NAMESPACE` 拼成了 `-DNACOS-NAMESPACE`，或者本地启动漏配环境变量时，应用仍能靠默认值正常起服；代价是想临时切到另一个命名空间时，拼错参数不会报错，而是静默回退到默认值（具体匹配机制见前一篇 [配置优先级笔记]({{ site.url }}/posts/spring-boot-k8s-nacos-config-priority/)）。
- **去默认值**（如 `${NACOS_PASSWORD}`）：变量漏传时占位符无法解析，应用会在启动阶段直接失败，既避免静默回退到预设值，也防止真实密码明文进入 Git。

实用折中是：`local` / `dev` 的地址和命名空间可以按需保留默认值图省事，线上由容器平台注入覆盖；**共享测试与生产环境的账密建议去掉默认值**（至少去掉 `password` 的默认值，仅本机独立 Demo 例外），线上通过容器环境变量或 K8s Secret 注入，本地在 IDEA 环境变量里配置。

# 二、本地连共享环境联调要注意什么

把 IDEA 的 `Active profiles` 改成 `dev`（或共用的 `local`）确实能一键连上对应环境的 Nacos，但拉下来的远程配置里同样带着该环境的 MQ 消费组和定时任务。

一旦共享环境里已经跑着同命名空间的远端实例，本地启动后两边读的是同一份配置，会直接出现两个副作用：

- 同一个 MQ 消费组的消息会被本地实例分走，别人正在测的请求可能掉进你本地断点或直接被消费掉；
- 未做分布式协调的定时任务会在本地和远端同时触发。

**解决办法**：

- 如果远端实例只是你自己的联调环境，启动本地前先停掉它；
- 临时连多人共用的 `dev` 排查问题时，如果项目提供了配置开关，就在 IDEA 启动参数里用 `-D` 关掉本地的 MQ 消费和定时任务，查完立刻停掉本地进程；确实需要调试消费逻辑时，使用独立的测试 Topic 和消费组（不要在同一 Topic 上另起消费组，否则新消费组会拿到同一份消息的副本，每条消息会被本地和远端各处理一遍，产生写库等副作用）。

# 三、多模块项目只在启动模块放配置文件

多模块工程（如 `demo-web`、`demo-service`、`demo-start`）里，如果多个模块下都有 `application.yml`，打成 Fat Jar 后一个落在 `BOOT-INF/classes/`，另一个包在 `BOOT-INF/lib/*.jar` 里。

Spring Boot 加载 `classpath:/application.yml` 时调用 `getResource` 只取 classpath 上命中的第一个文件，其余同名文件会被直接屏蔽，不会自动合并。Fat Jar 里 `BOOT-INF/classes/` 排在 `BOOT-INF/lib/` 前面，通常启动模块会胜出，但本地 IDE 与打 Jar 后的 classpath 顺序可能不同——经常出现删掉一处配置后，另一模块里的同名文件马上顶上来生效。

**解决办法**：全工程约定只在启动模块保留唯一一套 `application*.yml`，其他业务模块一律不放配置文件。

# 四、`optional:nacos:` 要不要去掉（附实测与兜底）

`optional:` 是 Spring Boot 原生的导入前缀，表示该配置源缺失时不终止启动 [1]。具体到 Nacos，它是否拦得住取决于加载器有没有把问题当作异常抛出（见下面的实测）。生产环境强依赖 Nacos 时建议去掉；本地或离线测试想脱离 Nacos 启动时可以加上。

但去掉 `optional:` 并不等于“只要拉不到配置就一定在导入阶段退出”。在 `Spring Boot 3.2.12` + `spring-cloud-starter-alibaba-nacos-config 2023.0.3.3` + `nacos-client 3.0.2` 下，先移走用户目录下的 `nacos` 本地快照目录，实测了四组场景：

| 场景 | 能否启动 | 关键日志与实际表现 |
| :--- | :--- | :--- |
| DataId 不存在（不带 `optional:`，无快照） | 导入阶段不退出，后续因缺数据源 URL 启动失败 | `NacosConfigDataLoader` 仅打 `WARN`：`config[dataId=demo-app-missing.yaml, ...] is empty`，进程继续初始化直到 Hikari 报缺少 `url` |
| 端口写错（不带 `optional:`，无快照） | 同上（完全断网未实测，据源码判断走同一路径） | 同样只打 `is empty` 的 `WARN`，导入阶段不报错，继续往下启动 |
| 鉴权失败 / 密码写错（不带 `optional:`） | 在 Nacos 导入阶段直接退出 | 控制台报 `APPLICATION FAILED TO START`，提示 `Config data resource ... does not exist`（Spring 对导入异常的固定文案，并非 DataId 不存在） |
| 鉴权失败 / 密码写错（带 `optional:nacos:` 对照） | 导入阶段跳过错误继续启动，后续因缺数据源 URL 失败 | 日志打出 `NacosException: http error, code=403` 与 `Error getting properties from nacos`（`optional=true`），Tomcat 照常初始化 |

对照 `nacos-client 3.0.2` 的 `NacosConfigService.getConfigInner`、`ClientWorker.queryConfigInner` 与 `spring-alibaba-nacos-config 2023.0.3.3` 的 `NacosConfigDataLoader` 源码，行为路径如下：

```text
DataId 不存在 (CONFIG_NOT_FOUND) ──► 清空快照，返回空内容 null ────┐
                                                                   ▼
连不上 / 端口错误 ──► 客户端接住异常 ──► 查本地快照 ──► 无快照返回 null ──► 打 WARN (is empty) ──► 继续启动

鉴权失败 (NO_RIGHT) ──► 原样抛出异常 ──► 不带 optional: ──► 导入阶段直接退出
                                     └─ 带 optional:   ──► 记日志跳过，继续启动
```

注意图中前两条分支的差别：`CONFIG_NOT_FOUND` 是服务端正常响应但没有这份配置，直接返回空内容；而端口写错或断网是客户端内部接住了网络异常再回退查快照。

在这几组测试中，去掉 `optional:` 后，密码错误会在配置导入阶段直接阻止启动；DataId 不存在、网络不可达且没有本地快照时，客户端返回的是 `null`，导入阶段仍会继续；其他异常场景本文未做实测。同时需要区分两种漏配：DataId 不存在是**整份配置没拿到**，而配置项漏配是**配置文件已正常加载但少了某个 Key**——两者都拦不住导入阶段，都需要靠后面的启动期校验来兜底。

## 光靠包内不留环境配置还不够，关键配置要加启动期校验

包内 `application.yml` 不留环境配置，只能保证“拉不到 Nacos 配置时没有旧配置可回退”，但不保证应用会因此起不来——数据源缺 `url` 会报错，下面这些情况却可能照常启动：

- Redis 没配 `host` 时默认连 `localhost:6379` 且是懒连接，启动时不一定报错；
- classpath 里如果带了 H2 等嵌入式库，数据源可能会自动配成内存库，不会报缺少 `url`；
- 网关、纯 MQ 消费者这类没有数据源的服务，可能会带着空配置直接起服。

要兜住“空配置或关键项漏配带病起服”，需要引入 `spring-boot-starter-validation`，并通过 `@Component`、`@EnableConfigurationProperties` 或 `@ConfigurationPropertiesScan` 注册配置类，挑**只存在于 Nacos 的核心配置项**做启动期强校验：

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

这类校验也有边界：`@NotBlank` 只能保证配置项非空，不能判断连的是不是目标环境，也识别不了过期的本地快照。

> **本地快照提醒**：`nacos-client` 默认会把拉取过的配置缓存在用户目录的 `nacos/config` 下。连不上 Nacos 时客户端会优先回退读取旧快照继续启动——测试「Nacos 不可达」时记得先移走快照目录；容器部署如果把该目录挂进了持久卷，网络故障时生产实例也可能读到过期配置。

# 小结

各环境的业务配置统一放在 Nacos，启动模块只保留极简公共底座和各环境的连接入口，生产环境显式指定 Profile；本地切环境只改 Active Profiles（连共享环境注意防抢 MQ 与定时任务）。去掉 `optional:` 在实测中只拦得住鉴权类导入异常，真正防止空配置或漏配带病起服的，是包内不留环境配置，再配合关键配置的启动期强校验。

# 参考资料

- [1] [Spring Boot Reference — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)（`spring.config.import`、`optional:` 语义与 Profile 文件加载规则）
- [2] [Spring Cloud Alibaba Wiki — Nacos Config](https://sca.aliyun.com/docs/2023/user-guide/nacos/quick-start/)（Nacos `spring.config.import` 导入方式与配置项说明）
