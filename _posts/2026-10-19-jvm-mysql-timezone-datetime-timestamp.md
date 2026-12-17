---
layout: post
title: 时间差了 8 小时之后，我怎么处理时区问题
slug: jvm-mysql-timezone-datetime-timestamp
categories: [Java]
description: 从 create_time 少 8 小时说起：原因、解决办法，以及我以后写时间字段的几条习惯
keywords: TimeZone, LocalDateTime, MySQL, DATETIME, TIMESTAMP
---

同一行记录里，上游给的 Unix 秒换算成北京时间是对的，`create_time` 却少了 8 小时。按它统计「今天」的数据，也跟着少了一截。

## 原因

`create_time` 是 Java 用 `LocalDateTime.now()` 写的。它取 JVM 默认时区的时间，结果本身不带时区。

本地 IDE 通常是东八区，容器往往默认 UTC。同一瞬间，本地写进去是 `10:00`，Pod 写进去是 `02:00`。写进 `DATETIME` 列后数据库照单全收，事后从值上看不出按哪个时区写的。

## 解决

我的目标很简单：JVM、Pod、数据库会话用同一个时区。业务只在国内，就都用东八区。

Pod 环境变量：

```text
TZ=Asia/Shanghai
```

JVM 启动参数（本地 IDE 也加上）：

```text
-Duser.timezone=Asia/Shanghai
```

JDBC URL（Connector/J 8.0.23+）：

```text
connectionTimeZone=%2B08:00&forceConnectionTimeZoneToSession=true
```

`%2B08:00` 就是 `+08:00`，用偏移量不依赖 MySQL 的时区表。

## 以后我这样写

**时间列**：用 `DATETIME`。它不按会话时区换算，写什么读什么；`TIMESTAMP` 会换算，并且最大只到 2038 年。`DATETIME` 并非没有时区问题，只是要由应用保证写入时区一致。

**时间来源**：由 Java 赋值。`create_time`、`update_time` 不在 DDL 里写 `DEFAULT CURRENT_TIMESTAMP` 和 `ON UPDATE`，SQL 里也不用 `NOW()`、`CURDATE()`。时间来源只留应用这一边（前提是各节点做好 NTP 同步）。

**非空约束**：一定有值的列设 `NOT NULL`。`create_time`、`update_time` 属于这类；`pay_time` 这种还没发生的时间允许 `NULL`。

**时间戳转换**：写明时区。

```java
LocalDateTime eventTime = LocalDateTime.ofInstant(
    Instant.ofEpochSecond(seconds), ZoneId.of("Asia/Shanghai"));
```

**手写更新**：自定义 `UPDATE` 记得带 `update_time`。漏了不会报错，旧值会一直留着，自动填充也不一定管得到自定义 SQL。

## 小结

下次再看到差 8 小时，先查 JVM 时区和数据库会话时区。新项目一开始就把上面三处配置好，比事后修数据省事得多；老系统动配置前，先核对历史数据原本按哪个时区写的，避免新旧数据混在同一列里。

## 参考资料

- [MySQL：DATE、DATETIME 和 TIMESTAMP](https://dev.mysql.com/doc/refman/8.0/en/datetime.html)
- [MySQL：时区支持](https://dev.mysql.com/doc/refman/8.0/en/time-zone-support.html)
- [Connector/J：时间类型处理参数](https://dev.mysql.com/doc/connector-j/en/connector-j-connp-props-datetime-types-processing.html)