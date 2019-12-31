# Kafka 幂等性和事务性

## 消息传输保障
- at most once  
每条消息传输零次或者一次，即消息可能会丢失。
- at least once  
每条消息会进行多次传输尝试，至少一次成功，即消息传输可能重复但不会丢失。
- exactly once  
每条消息有且只有一次，即消息传输既不会丢失也不会重复。

而 Kafka 其实有两次消息传递，一次生产者发送消息给 Kafka，一次消费者去 Kafka 消费消息，两次传递都会影响最终结果。两次都是精确一次，最终结果才是精确一次。两次中有一次会丢失消息，或者有一次会重复，那么最终的结果就是可能丢失或者重复的。

## Producer 端消息传递
### `acks`参数
acks 参数指定了必须要有多少个分区副本收到消息，生产者才会认为消息写入是成功的。这个参数对消息丢失的可能性有重要影响。该参数有如下选项。

### `max.in.flight.requests.per.connection`参数
该参数指定了生产者在收到服务器响应之前可以发送多少个消息。它的值越高，就会占用越多的内存，不过也会提升吞吐量。把它设为 1 可以保证消息是按照发送的顺序写入服务器的，即使发生了重试。

## Consumer 端消息传递

## 幂等性和事务性的配置

## 幂等性和事务性的原理

## 参考链接
- [如何实现Kafka精确传递一次语义](https://aijishu.com/a/1060000000006710)
- [Kafka Clients (at-most-once, at-least-once, exactly-once and Avro Client)](https://medium.com/@ajmalbabu/kafka-0-9-0-clients-db1f43257d30)