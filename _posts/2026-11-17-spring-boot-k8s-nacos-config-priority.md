---
layout: post
title: Spring Boot 容器化部署的配置优先级与排障笔记
slug: spring-boot-k8s-nacos-config-priority
categories: [Spring]
description: 从 Profile 改不动、SQL DEBUG 日志关不掉两个问题，理清容器化部署下的配置优先级
keywords: Spring Boot, Nacos, Kubernetes, Docker, JAVA_OPTS, 配置优先级
---

我遇到过两个现象：

1. 在 `JAVA_OPTS` 里加 `-DSPRING_PROFILES_ACTIVE=prod` 想改 Profile，重启后毫无反应。
2. 启动参数里加了 `-Dlogging.level.root=info`，控制台还在刷 MyBatis 的 SQL `DEBUG` 日志。

这两件事都和配置优先级有关。

> 基于 `Spring Boot 3.2.x`、`Spring Cloud Alibaba 2023.x`，用 `spring.config.import` 导入 Nacos 配置。

## 优先级

容器化部署里常用的 6 层，从高到低（完整顺序见 [1]）：

| 优先级 | 来源 | 例子 |
| :---: | :--- | :--- |
| 1 | 命令行参数 | `--spring.profiles.active=prod` |
| 2 | JVM 系统属性 | `-DNACOS_SERVER_ADDR=...` |
| 3 | 环境变量 | K8s `env:`、`Dockerfile` 的 `ENV` |
| 4 | Nacos 远程配置 | `spring.config.import: nacos:demo-app.yaml` |
| 5 | 包内环境配置 | `application-{profile}.yml` |
| 6 | 包内主配置 | `application.yml` |

两点注意：Nacos 配置优先于导入它的那个包内 `application-{profile}.yml`；普通键值按 Key 合并，列表则整体覆盖。

## 问题一：Profile 为什么改不掉

镜像构建时把环境名写进变量 `app_profile`，启动脚本再把它拼到命令行末尾：

```dockerfile
ARG PROFILE_ACTIVE=dev
ENV app_profile=${PROFILE_ACTIVE}
```

```bash
exec java $JAVA_OPTS -jar /app/demo-app.jar --spring.profiles.active=$app_profile
```

所以 `spring.profiles.active` 在第 1 层就确定了。`JAVA_OPTS` 里的 `-D` 排第 2，即使写成标准的 `-Dspring.profiles.active=prod` 也盖不住。

**解决办法：** 部署对应环境的镜像。临时切换就在容器环境变量里覆盖 `app_profile`。

### 为什么 `-DNACOS_SERVER_ADDR` 却能生效

`application-prod.yml` 里写的是占位符：

```yaml
spring:
  cloud:
    nacos:
      config:
        server-addr: ${NACOS_SERVER_ADDR}
```

没有更高层直接配置 `server-addr`，于是取到这个占位符，再按优先级查找 `NACOS_SERVER_ADDR`，找到了 `-D` 传入的值。它是给占位符赋值，和覆盖 Profile 不是一回事。

## 问题二：SQL 日志为什么关不掉

日志级别按包名匹配，越具体的越优先：

```text
root = INFO（-D 设置）
 └── com.example.order = DEBUG（application.yml 或 Nacos）
      └── com.example.order.mapper（继承 DEBUG，打印 SQL）
```

`root=info` 管不到单独配置了级别的包。Nacos 里没写这个 Key，`application.yml` 里遗留的 `DEBUG` 仍会生效。

**解决办法：** 找到 `DEBUG` 配在哪里。在包内就删掉，在 Nacos 就改成 `INFO`。

## 怎么验证

```bash
env | grep -i profile
ps aux | grep java   # 输出可能带密码，分享前先脱敏
```

注意变量名是 `app_profile`，所以 `echo $SPRING_PROFILES_ACTIVE` 是空的。再到启动日志里搜 `profile is active`，确认实际激活的环境。进容器的命令见 [常用的 kubectl 排障命令]({{ site.url }}/posts/k8s-ops-cheatsheet/)。

## 以后我这样配

1. 业务配置和日志级别放 Nacos。
2. `JAVA_OPTS` 只放 JVM 参数和 Nacos 寻址参数，业务 `-D` 会一直压住 Nacos。
3. 包内 `application.yml` 只留公共骨架，不放业务 `DEBUG`。
4. 密码通过 K8s Secret 注入环境变量，不写进 `-D`。

## 参考资料

- [1] [Spring Boot Reference — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
