# Kafka LogManager 的设计与实现

LogManager 部分是 Kafka 比较底层的代码，日志的读写、分段、清理和管理都是在这一部分完成的。

### 日志基本概念

在 Kafka 的官方文档中，最开始介绍 Kafka 的一句话是：

> Kafka is a distributed, partitioned, replicated commit log service. （0.10.0 之前）
> Apache Kafka is a distributed streaming platform. （0.10.0 及之后）

可以说在 KafkaStream 之前，Kafka 最开始的应用场景就是日志场景或 mq 场景，更多的扮演着一个存储系统，这是 Kafka 立家之本。

### 日志管理

### 日志刷新

### 日志清理

### 参考链接

- [Kafka 源码解析之日志管理（十一）](http://matt33.com/2018/03/12/kafka-log-manager/)