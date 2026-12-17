---
layout: post
title: Spring Boot 容器化部署的配置优先级与排障笔记
slug: spring-boot-k8s-nacos-config-priority
categories: [Spring]
description: 梳理 CI 打包、Dockerfile、启动脚本、JAVA_OPTS、Nacos 与 application.yml 的配置覆盖顺序，记录常见排障过程与全环境收归 Nacos 的配置方案
keywords: Spring Boot, Nacos, Kubernetes, Docker, JAVA_OPTS, 配置优先级
---

发版切环境时，想在容器平台的 `JAVA_OPTS` 里加 `-DSPRING_PROFILES_ACTIVE=prod` 改掉 Profile，重启后毫无反应；到了开发环境，控制台一直在刷 MyBatis 的 SQL `DEBUG` 日志，明明在启动参数里加了 `-Dlogging.level.root=info` 也没拦住。

顺着这两个现象往下查，把 CI 打包、`Dockerfile`、启动脚本、容器环境变量、JVM `JAVA_OPTS`、Nacos 和 `application.yml` 的生效顺序完整捋了一遍。

> 本文结论基于 `Spring Boot 3.2.x` + `Spring Cloud Alibaba 2023.x`（使用 `spring.config.import` 机制导入 Nacos 配置）。

# 一、6 层配置优先级

当同一个配置项在多个地方同时出现时，越靠近最终运行命令、越在外部注入的配置，优先级越高。

在容器化部署场景下，日常接触最多的 6 层配置源（`PropertySource`）从高到低排序如下：

| 优先级 | 配置来源 | 典型写法 / 位置 | 说明 |
| :---: | :--- | :--- | :--- |
| **1（最高）** | **Spring 命令行参数** | `java -jar app.jar --spring.profiles.active=prod` | 写在 `.jar` **后面**，启动脚本最终传入的参数 |
| **2** | **JVM 系统属性** (`-D`) | `JAVA_OPTS="-DNACOS_SERVER_ADDR=nacos.internal:8848"` | 写在 `-jar` **前面**，既能给 YAML 占位符赋值，也能覆盖 Nacos |
| **3** | **容器 / OS 环境变量** | K8s `env:` 或 `Dockerfile` 的 `ENV` | 同名时 K8s `env:` 覆盖 `Dockerfile` 的 `ENV` |
| **4** | **Nacos 远程配置中心** | `spring.config.import: nacos:demo-app.yaml` | 日常动态调整业务参数、数据源、日志级别的位置 |
| **5** | **包内环境专属配置** | Jar 包内的 `application-{profile}.yml` | 通常只用来存放连接 Nacos 的地址与命名空间占位符 |
| **6（最低）** | **包内主配置文件** | Jar 包内的 `application.yml` | 前面 1~5 层都没配的项，才会落到这里用默认值 |

这里有三个边界需要注意：

1. **简化模型**：上表提取的是容器化部署高频使用的 6 层，省略了 `SPRING_APPLICATION_JSON`、Jar 包外部挂载目录（`./config/`）等来源；完整顺序见 Spring Boot 官方外部化配置文档 [1]。
2. **第 4 名与第 5 名的顺序**：在 `ConfigData` 机制下，由 Jar 包内 `application-{profile}.yml` 通过 `spring.config.import` 导入的 Nacos 配置，默认优先于触发导入的那个本地 YAML 文件。如果工程把配置文件挂载在 Jar 外，或使用了不同版本的客户端，建议以实测为准。
3. **按 Key 穿透合并 vs 列表整体覆盖**：
   普通键值对可以把这 6 层看作 **6 张叠在一起的半透明图层**——只要上面 1~5 层没写某个 Key（比如 Nacos 里没配 `logging.level`），就会一路往下穿透到第 6 层 `application.yml` 读取默认值。但**数组 / List 类型的配置**（如 `items[0]`、`items[1]`）除外，Spring Boot 对列表是按整体覆盖的，高优先级只要配了同名列表，低优先级的整个列表都会被替掉 [1]。

---

# 二、从打包到连上 Nacos 的 4 步交接

一次发版从构建镜像到容器内拉取 Nacos 配置，一共经过 4 步：

```text
[1. 打包阶段] CI 传入构建参数 (如 prod)
                 ↓
              Maven Profile 激活 → 传给 Dockerfile 构建参数
                 ↓
              Dockerfile 写入镜像: ENV app_profile=prod
                 ↓
[2. 启动阶段] 容器平台拉起镜像，注入平台配置的 JAVA_OPTS，执行 entrypoint.sh:
              java $JAVA_OPTS -jar app.jar --spring.profiles.active=$app_profile
                 ↓
[3. 寻址阶段] Spring 读取第 1 名的 --spring.profiles.active=prod
              → 先读底包 application.yml (第 6 名)
              → 按命名规则自动加载 application-prod.yml (第 5 名)
                 ↓
[4. 合并阶段] 用第 2 名的 -DNACOS_* 替换 application-prod.yml 里的 ${NACOS_*:默认值}
              → 连上目标 Nacos 拉回远程配置 (第 4 名)
              → 按 1~6 名优先级合并所有配置项
```

## 1. `Dockerfile` 和启动脚本会冲突吗？

看到 `Dockerfile` 写了环境变量，启动脚本 `entrypoint.sh` 里又写了 `--spring.profiles.active`，容易以为两边重复。实际上它们是一存一取的配合关系：

```dockerfile
# Dockerfile：构建镜像时把环境名写进容器环境变量
ARG PROFILE_ACTIVE=dev
ENV app_profile=${PROFILE_ACTIVE}
```

```bash
# entrypoint.sh：容器启动时读出该变量，拼到命令行末尾（第 1 名）
exec java $JAVA_OPTS -jar /app/demo-app.jar --spring.profiles.active=$app_profile
```

看启动脚本时，要注意区分一条 `java` 命令里三个不同位置的参数：

```bash
java -Xmx1g -XX:+UseG1GC -Dserver.port=8081 -jar app.jar --server.port=8082
#    └──────── ① ──────┘ └─────── ② ──────┘              └─────── ③ ──────┘
```

- **位置 ①（JVM 自身参数）**：`-Xmx`、`-XX:`、`-javaagent`，由 JVM 直接消费，给虚拟机配内存、GC 和探针。
- **位置 ②（JVM 系统属性 `-D`）**：写在 `-jar` 前面，在 Spring 配置优先级里排**第 2 名**。
- **位置 ③（Spring 命令行参数 `--`）**：写在 `.jar` 后面，在 Spring 配置优先级里排**第 1 名**（上面这条命令最终端口是 `8082`）。

## 2. Spring 是怎么自动找到 `application-prod.yml` 的？

拿到 `--spring.profiles.active=prod` 后，Spring Boot 是怎么对应到文件的？

- **钥匙与房间**：`spring.profiles.active` 相当于钥匙，`application-prod.yml` 是用 `prod` 这把钥匙打开的房间。Spring 确定激活的 Profile 是 `prod` 后，会按内置的 `application-{profile}.yml` 命名约定自动去 `classpath` 下加载 `application-prod.yml`。
- **为什么 `application-prod.yml` 里没有写 `spring.profiles.active`？**
  一是因为因果顺序：必须先确定 Profile 是 `prod`，才会去打开 `application-prod.yml`；二是因为 **Spring Boot 2.4+ 明确禁止在环境专属文件**（`application-{profile}.yml`）中再次设置 `spring.profiles.active`，否则启动会直接抛 `InvalidConfigDataPropertyException` [2]。
- **为什么底包 `application.yml` 里还留着 `active: ${SPRING_PROFILES_ACTIVE:local}`？**
  在容器里确实没用上。因为启动脚本末尾的第 1 名（`--spring.profiles.active=prod`）已经定死了环境，第 6 名 `application.yml` 里的这行配置不管算出来是什么都会被忽略。保留它的作用是：**在本地用 IDE 直接点 Run 启动时**（不走容器的 `entrypoint.sh`），没人传命令行参数，它会自动回退激活 `local`，去加载 `application-local.yml`，进而连上本地联调专用的 Nacos 命名空间。

---

# 三、为什么同样在 `JAVA_OPTS` 里配 `-D`，有的失效、有的生效？

在容器平台的 `JAVA_OPTS` 里同时配了 `-DSPRING_PROFILES_ACTIVE=prod` 和 `-DNACOS_SERVER_ADDR=nacos.internal:8848`，前者改不掉环境，后者却能连上 Nacos。用不用把大写的 `-DNACOS_*` 改成小写？

**结论是不需要改小写。** 这两个 `-D` 之所以结果不同，是因为 Spring 绑定配置时分两步走：**先按属性源优先级找到第一个命中的配置源（PropertySource），再对命中的那个属性值做占位符解析（Placeholder Resolution）**：

```text
【例子 A：查 spring.profiles.active 时，-DSPRING_PROFILES_ACTIVE=prod 为什么输了？】
  步骤 1（按优先级找属性源）：从第 1 名往下找 spring.profiles.active
                             → 第 1 名命令行参数直接命中 --spring.profiles.active=dev
  步骤 2（解析占位符）：       命中值不含占位符，直接返回；不会去读第 6 名 application.yml
                             ↓
                          【结果：最终仍是 dev】

【例子 B：查 spring.cloud.nacos.config.server-addr 时，-DNACOS_SERVER_ADDR 为什么赢了？】
  步骤 1（按优先级找属性源）：第 1~4 名均未配置该属性 → 一路落到第 5 名 application-prod.yml
                             → 命中值 ${NACOS_SERVER_ADDR:192.0.2.10:8848}
  步骤 2（解析占位符）：       按第 1~6 名顺序找 NACOS_SERVER_ADDR 的值
                             → 命中第 2 名 JAVA_OPTS 里的 -DNACOS_SERVER_ADDR=...
                             ↓
                          【结果：替换成功，连上目标 Nacos】
```

## 1. 为什么 `-DSPRING_PROFILES_ACTIVE=prod` 改不掉环境？

假设拿了一个 `dev` 镜像（镜像内 `app_profile=dev`），想在 `JAVA_OPTS` 里加 `-DSPRING_PROFILES_ACTIVE=prod` 切到生产配置：

1. **先按优先级找 `spring.profiles.active`（在第 1 名直接命中）**：
   启动脚本 `entrypoint.sh` 末尾挂着**第 1 名**的 `--spring.profiles.active=dev`。Spring 从高到低查找 `spring.profiles.active` 时，在第 1 层就已经拿到字面量 `dev` 并返回，根本不会继续往下读**第 6 名** `application.yml` 里的 `${SPRING_PROFILES_ACTIVE:local}`。
2. **为什么 `-DSPRING_PROFILES_ACTIVE` 在第 2 名也没直接生效？**
   Spring 原生识别的 JVM 系统属性名是小写的 `-Dspring.profiles.active`，大写的 `SPRING_PROFILES_ACTIVE` 原生是给第 3 名操作系统环境变量做宽松绑定用的。写进 `JAVA_OPTS` 的 `-DSPRING_PROFILES_ACTIVE=prod` 只能靠底包里的 `${SPRING_PROFILES_ACTIVE:local}` 占位符中转，而底包已经被第 1 名压住了；哪怕换成标准小写的 `-Dspring.profiles.active=prod`，它也只排在第 2 名，依然盖不住第 1 名的命令行参数。

- **解决办法**：不要在 `JAVA_OPTS` 里加 `-DSPRING_PROFILES_ACTIVE`。正道是构建并部署对应环境的 `prod` 镜像；如果临时必须在容器平台切换环境，应该去容器环境变量 `env:` 里覆盖启动脚本读取的 `app_profile: prod`，让第 1 名 `--spring.profiles.active=$app_profile` 本身变成 `prod`。

## 2. 为什么 `-DNACOS_SERVER_ADDR` 和 `-DNACOS_NAMESPACE` 能生效？

看一眼 `application-prod.yml`（第 5 名）里的写法 [3]：

```yaml
spring:
  config:
    import: nacos:${NACOS_DATA_ID:demo-app.yaml}
  cloud:
    nacos:
      config:
        server-addr: ${NACOS_SERVER_ADDR:192.0.2.10:8848}
        namespace: ${NACOS_NAMESPACE:order-ns}
        username: ${NACOS_USERNAME:nacos}
        password: ${NACOS_PASSWORD:nacos}
        group: ${NACOS_GROUP:DEFAULT_GROUP}
```

1. **先按优先级找属性源**：查找 `spring.cloud.nacos.config.server-addr` 时，因为第 1~4 名都没有直接配置这个完整属性名，Spring 一路往下落到**第 5 名** `application-prod.yml`，命中值 `${NACOS_SERVER_ADDR:192.0.2.10:8848}`。
2. **再解析该值里的占位符**：发现命中值包含 `${...}` 后，Spring 再按优先级查找 `NACOS_SERVER_ADDR`：命令行 `--`（第 1 名）＞ `JAVA_OPTS` 里的 `-D`（**第 2 名**）＞ 容器 `env`（第 3 名）＞ 冒号后的默认值 `192.0.2.10:8848`。配在 `JAVA_OPTS` 里的 `-DNACOS_SERVER_ADDR` 直接胜出，完成替换并连上目标 Nacos。
3. **为什么不用改成小写？**
   大写的 `-DNACOS_SERVER_ADDR` 是配合 YAML 里的 `${NACOS_SERVER_ADDR}` 占位符使用的自定义变量名，简短好记；如果改成小写直接覆盖属性，必须写成完整的 Spring 标准属性名 `-Dspring.cloud.nacos.config.server-addr=...`，没有必要。

> **安全提示**：如果把 `-DNACOS_PASSWORD=...` 直接写在 `JAVA_OPTS` 里，进容器执行 `ps aux` 时进程参数里会看到明文密码。对安全敏感的环境，可将账密放在容器 `env`（或 K8s Secret）里注入，YAML 里的 `${NACOS_PASSWORD}` 同样能作为第 3 名读取到。

## 3. 占位符名字写错与跨环境覆盖

- **占位符名字差一个符号，会静默退回默认值**：
  `${NACOS_NAMESPACE:order-ns}` 是精确匹配字符串名字的。如果 YAML 里是下划线 `NACOS_NAMESPACE`，而在 `JAVA_OPTS` 里写成了中划线 `-DNACOS-NAMESPACE=new-ns`，Spring 匹配不上名字，不会报错，而是直接退回使用冒号后面的默认值 `order-ns`。
- **用 `dev` 镜像配生产 `-DNACOS_*` 参数会发生什么？**
  如果部署的是 `dev` 镜像（加载 `application-dev.yml`），但在 `JAVA_OPTS` 里配了生产的 `-DNACOS_SERVER_ADDR` 和 `-DNACOS_NAMESPACE`：**只要 `application-dev.yml` 里也写了同名的 `${NACOS_*}` 占位符（没有把地址写死成字面量），它依然会连上生产的 Nacos**。因为第 2 名的 `-D` 照样会把 `application-dev.yml` 里的占位符全部替换成生产地址。当然，为了避免容器显示 `dev` 实际却连着 `prod` 造成误判，发版时还是应该使用对应环境的镜像。

---

# 四、三个常见排障场景与验证方法

## 1. 进容器 `echo $SPRING_PROFILES_ACTIVE` 为什么是空的？

Linux 环境变量区分大小写。如果镜像 `Dockerfile` 里定义的是小写变量（如 `ENV app_profile=dev`），容器里就没有大写的 `SPRING_PROFILES_ACTIVE`。

进容器核对真实环境时，用下面两条命令最准（进容器和查看 Pod 配置的常用命令可参考 [常用的 kubectl 排障命令]({{ site.url }}/posts/k8s-ops-cheatsheet/)）：

```bash
# 忽略大小写查环境变量
env | grep -i profile

# 直接看 java 进程实际带了什么参数（注意输出可能包含敏感信息，截图分享前先脱敏）
ps aux | grep java
```

除了进容器，也可以通过两种方式确认最终生效的配置：

- **看启动日志**：搜 `The following 1 profile is active: "prod"` 确认当前激活的 Profile，再搜关键词 `nacos` 或配置文件名（如 `demo-app.yaml`）核对实际拉取的远程配置。
- **查 Actuator 端点或 `--debug` 日志**：如果内部调试环境开启了 `/actuator/env` 端点，可以直接看到每个配置项来自哪个 `PropertySource` 与来源位置；Spring Boot 3.2 默认对所有属性值做脱敏（`management.endpoint.env.show-values` 默认为 `never`），只有在调试环境显式放开后才能看到明文值（生产环境不要对外暴露该端点，也不要随意配置为 `always`，避免凭证外泄）。

## 2. 配了 `-Dlogging.level.root=info`，为什么还在刷 SQL `DEBUG`？

在 `JAVA_OPTS` 里加了 `-Dlogging.level.root=info`，控制台还是满屏 MyBatis SQL，原因是日志框架遵循**「包路径越具体，优先级越高（子包覆盖父包）」**：

```text
root (被 -D 设为 INFO)
 ├── org.springframework (未单独配置 → 继承 root 的 INFO)
 └── com.example.order (在 application.yml 或 Nacos 里配了 DEBUG → 覆盖 root)
      └── com.example.order.mapper (继承父包 DEBUG → 持续打印 SQL)
```

- `-Dlogging.level.root=info` 只管最顶层的 `root`，管不住下面单独配置了 `DEBUG` 的业务包或 Mapper 包。
- 哪怕 Nacos 里没有写任何 `logging.level` 配置，由于**按 Key 穿透**，底层 `application.yml` 里遗留的 `com.example.order: DEBUG` 仍然会穿透生效。
- 另外，如果项目重构改过包名（比如从 `com.old.app` 迁到了 `com.example.order`），以前留在 `JAVA_OPTS` 里的 `-Dlogging.level.com.old.app=DEBUG` 就不再匹配任何类了。
- **解决办法**：先确认 `DEBUG` 配在底包还是 Nacos——如果写死在底包 `application.yml` 里，直接删掉；如果配在 Nacos 里，直接在对应环境的 Nacos 控制台把该业务包或 Mapper 包调成 `INFO`（如 `logging.level.com.example.order.mapper: INFO`）。各环境日志级别统一收进 Nacos 后，Spring Cloud Alibaba 配合 Spring Cloud 的 `LoggingRebinder` 支持修改 `logging.level.*` 动态生效，排查问题时临时调成 `DEBUG`、查完调回即可，无需改包或重启。

## 3. 为什么别在 `JAVA_OPTS` 里放业务 `-D` 或 `-Dlogging`？

同样是 `-D` 参数，建议区分对待：

- **Nacos 寻址参数**（`-DNACOS_SERVER_ADDR`、`-DNACOS_NAMESPACE` 等）：只在启动连 Nacos 时用一次，放在容器平台的 `JAVA_OPTS` 或 `env` 里完全正常。
- **业务开关与具体包日志级别**（`-Dlogging.level.xxx`、`-Dcustom.switch`）：这类参数日常需要在 Nacos 控制台动态修改。一旦写进 **第 2 名**（`JAVA_OPTS`），就会一直压住 **第 4 名（Nacos）**——之后在 Nacos 网页上怎么改都不会生效，必须去容器平台改启动参数并重启容器。

---

# 五、配置文件拆分模板（全环境收归 Nacos）

在配置没有收口到 Nacos 之前，线上最容易踩中三个隐患：

1. **漏配回退**：如果底包 `application.yml`（第 6 名）里塞满了本地测试库、Redis、Kafka 地址或灰度名单，生产 Nacos 只要漏配某一项，就会穿透回退到底包，把测试配置带到线上。
2. **加载异常被静默跳过**：如果 `application-prod.yml` 里写了 `optional:nacos:...`，当 Nacos 鉴权失败、配置解析报错或客户端初始化异常时，Spring 会跳过异常继续启动，进而带着底包 `application.yml` 里的旧配置跑起来。
3. **多模块同名配置冲突**：如果 `order-web` 和 `order-server` 两个模块下都有 `application.yml`，打成 Fat Jar 后一个在 `BOOT-INF/classes/`，另一个在 `BOOT-INF/lib/*.jar`，运行时并不是自动合并，而是按 classpath 顺序静默覆盖（且 IDE 启动与打 Jar 后的加载顺序可能不一致）；删掉其中一个模块里的配置，另一个模块里的同名配置仍可能生效。

最彻底的做法是：**只在启动模块保留唯一一套极简配置**，把所有环境的业务配置、数据源与中间件账密全部收归 Nacos，连 `application-local.yml` 也只保留 Nacos 入口（同时顺手清理 Spring Boot 3.x 下默认不再加载的遗留 `bootstrap.yml`）。

## 1. `application.yml`（只留跨环境公共骨架 + 默认 `local`）

```yaml
server:
  port: 8080

spring:
  application:
    name: demo-app
  profiles:
    # 本地 IDE 直接点 Run 时无外部参数，默认激活 local，加载 application-local.yml
    active: ${SPRING_PROFILES_ACTIVE:local}
```

这里不放任何环境的 IP、账密、业务开关或业务 `DEBUG` 日志，确保底包干净，不会发生「Nacos 漏配后穿透回退到测试配置」。

## 2. `application-{env}.yml`（全环境只做 Nacos 入口，去掉 `optional:`）

`local`、`dev`、`test`、`prod` 四个环境采用同一套结构——统一拉取固定 DataId（如 `demo-app.yaml`），靠不同的 Nacos `namespace`（或集群地址）隔离环境：

```yaml
# application-prod.yml（dev / test / local 结构一致，仅默认 server-addr / namespace 不同）
spring:
  config:
    # 去掉 optional:，避免 Nacos 初始化失败、鉴权报错或解析异常被静默跳过
    import: nacos:${NACOS_DATA_ID:demo-app.yaml}
  cloud:
    nacos:
      config:
        enabled: true
        server-addr: ${NACOS_SERVER_ADDR:192.0.2.10:8848}
        file-extension: yaml
        namespace: ${NACOS_NAMESPACE:order-ns}
        username: ${NACOS_USERNAME:nacos}
        password: ${NACOS_PASSWORD:nacos}
        group: ${NACOS_GROUP:DEFAULT_GROUP}
```

使用这套写法时，有两点边界需要注意：

- **去掉 `optional:` 不等于“断网必退”，仍需配合空底包与启动期校验**：在 Spring Cloud Alibaba `2023.x` 与 Nacos Client 的默认实现下，去掉 `optional:` 能在 `ConfigService` 初始化失败、鉴权拒绝（`NO_RIGHT`）或 YAML 解析报错时抛出 `ConfigDataResourceNotFoundException` 阻止启动；但遇到普通网络超时或 Server 不可达时，Nacos 客户端内部会捕获异常并尝试回退到本地快照（有快照就用旧快照启动，无快照则返回空内容），而拉回空内容或 `namespace` / DataId 写错时，加载器只打一条 `WARN`，不会触发 `optional:` 报错（不同客户端小版本行为可能有差异，以所用版本实测为准）。因此真正的兜底需要**空底包 + 应用对关键配置（如数据源 URL、必选业务项）的启动期强校验**——拉不到有效配置时在 Bean 初始化或配置校验阶段立刻 Fail-Fast，避免带病起服。
- **是否去掉占位符默认值**：上面保留 `:order-ns` 等默认值是为了兼容现有部署习惯；如果想追求更严格的校验（外部漏传或拼错 `-DNACOS_NAMESPACE` 时立刻阻止启动），可以直接去掉冒号和默认值，写成 `${NACOS_SERVER_ADDR}`、`${NACOS_NAMESPACE}`。

## 3. 为什么本地也走 Nacos，以及联调注意事项

把 `local` 也收归 Nacos，核心收益是**单一配置源与链路一致**：不再维护“本地 YAML 一份、Nacos 一份”两套配置，而且本地开发时就能直接验证 Nacos 动态刷新、DataId 命名等真实链路行为。代价是首次启动或无本地有效快照时依赖 Nacos 可达（拉不到关键配置会起不来）；如果团队没有可用的本地或联调 Nacos，把本地联调配置留在 `application-local.yml` 作为替代方案即可，只要保证不塞回主 `application.yml`，同样不会污染线上。

在全量走 Nacos 的模式下，本地 IDE 直接点 Run 会自动激活 `local`，通过 `application-local.yml` 连上 `local` 命名空间（如 `order-local`）拉取配置。如果团队同时在测试服务器上部署了一套 `local` 环境实例，**本地 IDE 启动前记得先把远端 `local` 实例停掉**——两边读的是同一份 Nacos 配置，同时在线时，同一 MQ 消费组的消息可能被远端实例分走，未做分布式协调的定时任务也会在多实例上同时触发。

---

# 六、配置存放位置速查表

| 配置位置 | 优先级 | 适合放什么 | 不建议放什么 |
| :--- | :---: | :--- | :--- |
| **启动脚本末尾** `--` | **1** | `--spring.profiles.active=$app_profile` | 写死业务参数 |
| **容器平台** `JAVA_OPTS` | **2** | • JVM 内存/GC/探针（`-Xmx`、`-XX:+UseG1GC`、`-javaagent`）<br>• Nacos 寻址参数（`-DNACOS_SERVER_ADDR`、`-DNACOS_NAMESPACE`、`-DNACOS_DATA_ID` 等，注意符号与 YAML 占位符一致） | • 需在 Nacos 动态调整的业务开关或 `-Dlogging.level...`（会压住第 4 名）<br>• `-DSPRING_PROFILES_ACTIVE`（会被第 1 名覆盖） |
| **容器** `env:` / `Dockerfile` | **3** | 镜像环境标识（`ENV app_profile`）、基础设施环境变量或敏感凭证 | 频繁变动的业务参数 |
| **Nacos 远程配置中心** | **4** | 全环境的数据源、Redis、MQ、业务开关、各包名 `logging.level` | `spring.profiles.active` |
| `application-{env}.yml` | **5** | 仅保留 Nacos 入口（去掉 `optional:`）及 `${NACOS_*}` 占位符，`local` / `dev` / `test` / `prod` 保持一致 | 散落的业务参数、测试库账密（避免与 Nacos 两头维护） |
| `application.yml`<br>*(仅启动模块保留一份)* | **6** | `server.port`、`spring.application.name`、`active: ${SPRING_PROFILES_ACTIVE:local}` 等极简骨架 | 任何环境的数据库/中间件地址、账密、灰度名单或业务 `DEBUG` 日志 |

# 参考资料

- [1] [Spring Boot Reference — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)（官方外部化配置优先级顺序、`spring.config.import` 及列表类型配置的整体覆盖规则）
- [2] [Spring Boot 2.4 ConfigData Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-Config-Data-Migration-Guide)（`ConfigData` 机制与环境专属文件禁止设置 `spring.profiles.active`）
- [3] [Spring Cloud Alibaba Wiki — Nacos Config](https://sca.aliyun.com/docs/2023/user-guide/nacos/quick-start/)（Nacos `spring.config.import` 导入方式与配置项说明）
