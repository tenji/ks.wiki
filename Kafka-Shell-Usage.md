# Kafka 命令行使用
## 创建
- 创建`Topic`
    ```console
    bin/kafka-topics.sh --zookeeper node01:2181 --create --topic t_cdr --partitions 30  --replication-factor 2
    ```

    注： partitions 指定 topic 分区数，replication-factor 指定 topic 每个分区的副本数
## 删除
- 删除`Topic`，慎用，只会删除zookeeper中的元数据，消息文件须手动删除
    ```console
    bin/kafka-topics.sh --zookeeper node01:2181 --delete --topic t_cdr
    ```

执行完上方命令之后，如果没有配置`delete.topic.enable=true`则此时`Topic`的状态为：`- marked for deletion`


## 查询
- 查询所有`Topic`列表
    ```console
    bin/kafka-topics.sh --zookeeper node01:2181 --list
    ```

- 查询指定`Topic`信息
    ```console
    bin/kafka-topics.sh --zookeeper node01:2181 --describe --topic t_cdr
    ```

## 生产
- 控制台向`Topic`生产数据（注意：生产数据时使用的是`broker`的端口）
    ```console
    bin/kafka-console-producer.sh --broker-list node01:9092 --topic t_cdr
    ```

## 消费
- 控制台消费`Topic`的数据
    ```console
    bin/kafka-console-consumer.sh --zookeeper node01:2181 --topic t_cdr --from-beginning
    ```
新版本的 Kafka 直接指定 Broker List 来消费：
```console
bin/kafka-console-consumer.sh --bootstrap-server node01:9092 --topic t_cdr --from-beginning
```
## ZK启动停止
- 启动ZK
    ```console
    nohup bin/zookeeper-server-start.sh config/zookeeper.properties >> logs/zookeeper.log &
    ```

- 停止ZK
    ```console
    bin/zookeeper-server-stop.sh
    ```

## Kafka启动停止
- 启动Kafka
    ```console
    nohup bin/kafka-server-start.sh config/server.properties &
    ```

- 停止Kafka
    ```console
    bin/kafka-server-stop.sh
    ```

## 参考链接
- [Kafka Shell基本命令](http://www.cnblogs.com/xiaodf/p/6093261.html)