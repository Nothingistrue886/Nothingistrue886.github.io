---
layout: post
title: Spring Boot 容器化启动命令与配置优先级笔记
slug: spring-boot-k8s-nacos-config-priority
categories: [Spring]
description: 梳理 Dockerfile、启动脚本、JAVA_OPTS、Nacos 与 application.yml 的配置覆盖顺序，排查 Profile 改不动与 SQL DEBUG 日志关不掉两个问题
keywords: Spring Boot, Nacos, Kubernetes, Docker, JAVA_OPTS, 配置优先级
---

这篇文章源于两个具体的配置问题：

1. 看启动脚本和部署配置时的疑问：在容器平台的 `JAVA_OPTS` 里配 `-DSPRING_PROFILES_ACTIVE=prod` 能不能改掉镜像原本的 Profile？同样写在 `JAVA_OPTS` 里的 `-DNACOS_*` 为什么又能生效？
2. 在 `dev` 环境实际遇到的困惑：在 Nacos 里给业务包配了 `DEBUG` 日志，但容器 JVM 启动参数里明明写了 `-Dlogging.level.root=info`（优先级高于 Nacos），控制台还是在刷 MyBatis 的 SQL 日志。

顺着这两个问题，把 CI 打包、`Dockerfile`、启动脚本、容器环境变量、JVM `JAVA_OPTS`、Nacos 和 `application.yml` 的生效顺序完整捋了一遍。

先说结论：`--spring.profiles.active` 的优先级高于 `-D`，所以 `-DSPRING_PROFILES_ACTIVE` 改不掉 Profile；配置优先级只对同一个 Key 生效，`root` 和具体业务包不是同一个 Key，日志框架按具体包名优先于 `root`，所以 `-Dlogging.level.root=info` 压不住 Nacos 里单独配的 `DEBUG`。

> 本文结论基于 `Spring Boot 3.2.x` + `Spring Cloud Alibaba 2023.x`（使用 `spring.config.import` 机制导入 Nacos 配置）。

# 一、启动命令与参数位置

## `Dockerfile` 与启动脚本

打包时，CI 传入环境参数，经 Maven Profile 传给 `Dockerfile` 构建参数，最后写进镜像。

`Dockerfile` 和启动脚本 `entrypoint.sh` 是一存一取的配合关系：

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
- **位置 ②（JVM 系统属性）** (`-D`)：写在 `-jar` 前面，在 Spring 配置优先级里排**第 2 名**。
- **位置 ③（Spring 命令行参数）** (`--`)：写在 `.jar` 后面，在 Spring 配置优先级里排**第 1 名**（上面这条命令最终端口是 `8082`）。

## 挂载 Java Agent（如 SkyWalking）

`-javaagent` 属于位置 ① 的 JVM 参数，必须写在 `-jar` 前面；写到 jar 后面只会被当成应用参数。

```bash
# 示意：仅演示 -javaagent 相对 -jar 的位置，生产通常由平台自动注入或通过环境变量拼入
java -javaagent:/opt/skywalking/agent/skywalking-agent.jar -Dskywalking.agent.service_name=demo-app -jar app.jar --spring.profiles.active=prod
```

如果容器平台已经开启了 Agent 自动注入，就不要再在 `JAVA_OPTS` 或启动环境变量里重复配一份 `-javaagent`，避免探针重复挂载导致启动报错。

# 二、6 层配置优先级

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

# 三、为什么 `-DSPRING_PROFILES_ACTIVE` 失效，`-DNACOS_*` 却生效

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

## 1. 为什么 `-DSPRING_PROFILES_ACTIVE=prod` 改不掉环境

假设拿了一个 `dev` 镜像（镜像内 `app_profile=dev`），想在 `JAVA_OPTS` 里加 `-DSPRING_PROFILES_ACTIVE=prod` 切到生产配置：

1. **先按优先级找属性源**（在第 1 名直接命中）：
   启动脚本 `entrypoint.sh` 末尾挂着**第 1 名**的 `--spring.profiles.active=dev`。Spring 从高到低查找 `spring.profiles.active` 时，在第 1 层就已经拿到字面量 `dev` 并返回，根本不会继续往下读**第 6 名** `application.yml` 里的 `${SPRING_PROFILES_ACTIVE:local}`。
2. **第 2 名也没直接生效的原因**：
   Spring 原生识别的 JVM 系统属性名是小写的 `-Dspring.profiles.active`，大写的 `SPRING_PROFILES_ACTIVE` 原生是给第 3 名操作系统环境变量做宽松绑定用的。写进 `JAVA_OPTS` 的 `-DSPRING_PROFILES_ACTIVE=prod` 只能靠底包里的 `${SPRING_PROFILES_ACTIVE:local}` 占位符中转，而底包已经被第 1 名压住了；哪怕换成标准小写的 `-Dspring.profiles.active=prod`，它也只排在第 2 名，依然盖不住第 1 名的命令行参数。

- **解决办法**：不要在 `JAVA_OPTS` 里加 `-DSPRING_PROFILES_ACTIVE`。正道是构建并部署对应环境的 `prod` 镜像；如果临时必须在容器平台切换环境，应该去容器环境变量 `env:` 里覆盖启动脚本读取的 `app_profile: prod`，让第 1 名 `--spring.profiles.active=$app_profile` 本身变成 `prod`。

## 2. 为什么 `-DNACOS_SERVER_ADDR` 和 `-DNACOS_NAMESPACE` 能生效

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
3. **为什么不用改成小写**：
   大写的 `-DNACOS_SERVER_ADDR` 是配合 YAML 里的 `${NACOS_SERVER_ADDR}` 占位符使用的自定义变量名，简短好记；如果改成小写直接覆盖属性，必须写成完整的 Spring 标准属性名 `-Dspring.cloud.nacos.config.server-addr=...`，没有必要。

> **安全提示**：如果把 `-DNACOS_PASSWORD=...` 直接写在 `JAVA_OPTS` 里，进容器执行 `ps aux` 时进程参数里会看到明文密码。对安全敏感的环境，可将账密放在容器 `env`（或 K8s Secret）里注入，YAML 里的 `${NACOS_PASSWORD}` 同样能作为第 3 名读取到。

## 3. 占位符名字写错与跨环境覆盖

- **占位符名字差一个符号，会静默退回默认值**：
  `${NACOS_NAMESPACE:order-ns}` 是精确匹配字符串名字的。如果 YAML 里是下划线 `NACOS_NAMESPACE`，而在 `JAVA_OPTS` 里写成了中划线 `-DNACOS-NAMESPACE=new-ns`，Spring 匹配不上名字，不会报错，而是直接退回使用冒号后面的默认值 `order-ns`。
- **跨环境混用镜像与参数**：
  如果部署的是 `dev` 镜像（加载 `application-dev.yml`），但在 `JAVA_OPTS` 里配了生产的 `-DNACOS_SERVER_ADDR` 和 `-DNACOS_NAMESPACE`，只要 `application-dev.yml` 里也写了同名的 `${NACOS_*}` 占位符（没有把地址写死成字面量），**它依然会连上生产的 Nacos**。因为第 2 名的 `-D` 照样会把 `application-dev.yml` 里的占位符全部替换成生产地址。为了避免容器显示 `dev` 实际却连着 `prod` 造成误判，发版时还是应该使用对应环境的镜像。

# 四、为什么 `-Dlogging.level.root=info` 压不住 SQL `DEBUG`

在 `dev` 环境的 Nacos 里给业务包配了 `DEBUG` 日志，容器 `JAVA_OPTS` 里明明写了 `-Dlogging.level.root=info`（第 2 名，优先级高于第 4 名 Nacos），控制台却还是在刷 MyBatis SQL。原因是配置优先级只对**同一个 Key**生效，而日志框架遵循**「包路径越具体，优先级越高（子包覆盖父包）」**：

```text
root (被 -D 设为 INFO)
 ├── org.springframework (未单独配置 → 继承 root 的 INFO)
 └── com.example.order (在 application.yml 或 Nacos 里配了 DEBUG → 覆盖 root)
      └── com.example.order.mapper (继承父包 DEBUG → 持续打印 SQL)
```

- `-Dlogging.level.root=info` 只管最顶层的 `root`，管不住下面单独配置了 `DEBUG` 的业务包或 Mapper 包。
- 哪怕 Nacos 里没有写任何 `logging.level` 配置，由于**按 Key 穿透**，底层 `application.yml` 里遗留的 `com.example.order: DEBUG` 仍然会穿透生效。
- **解决办法**：先确认 `DEBUG` 配在底包还是 Nacos——如果写死在底包 `application.yml` 里，直接删掉；如果配在 Nacos 里，直接在对应环境的 Nacos 控制台把该业务包或 Mapper 包调成 `INFO`（如 `logging.level.com.example.order.mapper: INFO`）。各环境日志级别统一收进 Nacos 后，Spring Cloud Alibaba 配合 Spring Cloud 的 `LoggingRebinder` 支持修改 `logging.level.*` 动态生效，排查问题时临时调成 `DEBUG`、查完调回即可，无需改包或重启。

## 为什么别在 `JAVA_OPTS` 里放业务 `-D` 或 `-Dlogging`

同样是 `-D` 参数，建议区分对待：

- **Nacos 寻址参数**（`-DNACOS_SERVER_ADDR`、`-DNACOS_NAMESPACE` 等）：只在启动连 Nacos 时用一次，放在容器平台的 `JAVA_OPTS` 或 `env` 里完全正常。
- **业务开关与具体包日志级别**（`-Dlogging.level.xxx`、`-Dcustom.switch`）：这类参数日常需要在 Nacos 控制台动态修改。一旦写进 **第 2 名**（`JAVA_OPTS`），就会一直压住 **第 4 名（Nacos）**——之后在 Nacos 网页上怎么改都不会生效，必须去容器平台改启动参数并重启容器。

# 五、核对容器里真正生效的配置

要确认容器里实际生效的环境和配置，直接用下面两种方式核对即可（进容器和查看 Pod 配置的常用命令可参考 [常用的 kubectl 排障命令]({{ site.url }}/posts/k8s-ops-cheatsheet/)）：

1. **进容器查环境变量和进程启动参数**：

```bash
# 查找 Profile 相关环境变量
env | grep -i profile

# 直接看 java 进程实际带了什么参数（注意输出可能包含敏感信息，截图分享前先脱敏）
ps aux | grep java
```

2. **看应用启动日志**：搜 `The following 1 profile is active: "prod"` 确认当前激活的 Profile，再搜关键词 `nacos` 或配置文件名（如 `demo-app.yaml`）核对实际拉取的远程配置。

# 六、Spring 如何加载 `application-{profile}.yml`

拿到 `--spring.profiles.active=prod` 后，Spring Boot 按以下规则加载环境配置：

- **按命名约定自动加载**：Spring 确定激活的 Profile 是 `prod` 后，按 `application-{profile}.yml` 的命名约定去 `classpath` 下加载 `application-prod.yml`。
- **环境专属文件不能再设 Profile**：`application-prod.yml` 里不写 `spring.profiles.active`，一是因为因果顺序（必须先确定 Profile 是 `prod`，才会去打开 `application-prod.yml`），二是因为 **Spring Boot 2.4+ 明确禁止在环境专属文件**（`application-{profile}.yml`）中再次设置 `spring.profiles.active`，否则启动会直接抛 `InvalidConfigDataPropertyException` [2]。
- **底包保留默认 Profile 的作用**（`active: ${SPRING_PROFILES_ACTIVE:local}`）：在容器里确实没用上。因为启动脚本末尾的第 1 名（`--spring.profiles.active=prod`）已经定死了环境，第 6 名 `application.yml` 里的这行配置不管算出来是什么都会被忽略。保留它的作用是：**在本地用 IDE 直接点 Run 启动时**（不走容器的 `entrypoint.sh`），没人传命令行参数，它会自动回退激活 `local`，去加载 `application-local.yml`，进而连上本地联调专用的 Nacos 命名空间。

# 参考资料

- [1] [Spring Boot Reference — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)（官方外部化配置优先级顺序、`spring.config.import` 及列表类型配置的整体覆盖规则）
- [2] [Spring Boot 2.4 ConfigData Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-Config-Data-Migration-Guide)（`ConfigData` 机制与环境专属文件禁止设置 `spring.profiles.active`）
- [3] [Spring Cloud Alibaba Wiki — Nacos Config](https://sca.aliyun.com/docs/2023/user-guide/nacos/quick-start/)（Nacos `spring.config.import` 导入方式与配置项说明）
