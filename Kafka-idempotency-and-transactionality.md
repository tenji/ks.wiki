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
### At-most-once Kafka Consumer (Zero or more deliveries)
最多一次消费语义是 Kafka 消费者的默认实现，配置这种消费者最简单的方式是：

1. `enable.auto.commit`设置为`true`。
2. `auto.commit.interval.ms`设置为一个较低的时间范围。
3. `consumer.commitSync()`不要调用该方法。

由于上面的配置，就可以使得 Kafka 有线程负责按照指定间隔提交 Offset，但是这种方式会使得kafka消费者有两种消费语义：

`At-most-once`，消费者的 Offset 已经提交，但是消息还在处理，这个时候挂了，再重启的时候会从上次提交的 Offset 处消费，导致上次在处理的消息部分丢失。

`At-least-once`，消费者已经处理完了，但是 Offset 还没提交，那么这个时候消费者挂了，就会导致消费者重复消费消息处理。但是由于`auto.commit.interval.ms`设置为一个较低的时间范围，会降低这种情况出现的概率。

也就是在这种配置下，大概率会满足`at most once`，极小概率出现`at least once`。
### At-Least-Once Kafka Consumer (One or more message deliveries, duplicate possible)
实现最少一次消费语义的消费者也很简单。

1. 设置`enable.auto.commit`为`false`
2. 消息处理完之后手动调用`consumer.commitSync()`

这种方式就是要手动在处理完该次 poll 得到消息之后，调用 Offset 异步提交函数`consumer.commitSync()`。建议是消费者内部实现幂等（），来避免消费者重复处理消息进而得到重复结果。`at most once`发生的场景是消费者的消息处理完并输出到结果库（也可能是部分处理完），但是 Offset 还没提交，这个时候消费者挂掉了，再重启的时候会重新消费并处理消息。

### Exactly-once-Kafka Consumer via subscribe (one and only one message delivery)
使用`subscribe`实现`exactly once`很简单，具体思路如下：

1. 将`enable.auto.commit`设置为`false`。
2. 不调用`consumer.commitSync()`。
3. 使用`subcribe`订阅 topic。
4. 实现一个`ConsumerRebalanceListener`，在该 listener 内部执行 `consumer.seek(topicPartition ,offset)`，从指定的 topic/partition 的 offset 处启动。
5. 在处理消息的时候，要保存住每条消息的 offset。以原子事务的方式保存 offset 和处理的消息结果。传统数据库实现原子事务比较简单。但对于非传统数据库，比如 hdfs 或者 nosql，为了实现这个目标，只能将 offset 与消息保存在一起。
6. 实现幂等，作为保护层。

代码实现如下：
```Java
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;

import java.util.Arrays;
import java.util.Properties;
public class ExactlyOnceDynamicConsumer {

    private static OffsetManager offsetManager = new OffsetManager("storage2");

    public static void main(String[] str) throws InterruptedException {

        System.out.println("Starting ManualOffsetGuaranteedExactlyOnceReadingDynamicallyBalancedPartitionConsumer ...");

        readMessages();

    }

    /**
     */
    private static void readMessages() throws InterruptedException {

        KafkaConsumer<String, String> consumer = createConsumer();

        // Manually controlling offset but register consumer to topics to get dynamically assigned partitions.
        // Inside MyConsumerRebalancerListener use consumer.seek(topicPartition,offset) to control offset

        consumer.subscribe(Arrays.asList("normal-topic"), new MyConsumerRebalancerListener(consumer));

        processRecords(consumer);
    }

    private static KafkaConsumer<String, String> createConsumer() {
        Properties props = new Properties();
        props.put("bootstrap.servers", "localhost:9092");
        String consumeGroup = "cg3";

        props.put("group.id", consumeGroup);

        // Below is a key setting to turn off the auto commit.
        props.put("enable.auto.commit", "false");
        props.put("heartbeat.interval.ms", "2000");
        props.put("session.timeout.ms", "6001");

        // Control maximum data on each poll, make sure this value is bigger than the maximum single record size
        props.put("max.partition.fetch.bytes", "40");

        props.put("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
        props.put("value.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
        return new KafkaConsumer<String, String>(props);
    }

    private static void processRecords(KafkaConsumer<String, String> consumer) {

        while (true) {

            ConsumerRecords<String, String> records = consumer.poll(100);

            for (ConsumerRecord<String, String> record : records) {

                System.out.printf("offset = %d, key = %s, value = %s\n", record.offset(), record.key(), record.value());
                offsetManager.saveOffsetInExternalStore(record.topic(), record.partition(), record.offset());

            }
        }
    }


}

public class MyConsumerRebalancerListener implements org.apache.kafka.clients.consumer.ConsumerRebalanceListener {

    private OffsetManager offsetManager = new OffsetManager("storage2");
    private Consumer<String, String> consumer;

    public MyConsumerRebalancerListener(Consumer<String, String> consumer) {
        this.consumer = consumer;
    }

    public void onPartitionsRevoked(Collection<TopicPartition> partitions) {

        for (TopicPartition partition : partitions) {

            offsetManager.saveOffsetInExternalStore(partition.topic(), partition.partition(), consumer.position(partition));
        }
    }

    public void onPartitionsAssigned(Collection<TopicPartition> partitions) {


        for (TopicPartition partition : partitions) {
            consumer.seek(partition, offsetManager.readOffsetFromExternalStore(partition.topic(), partition.partition()));
        }
    }


}

/**
 * The partition offset are stored in an external storage. In this case in a file system.
 * <p/>
 */
public class OffsetManager {


    private String storagePrefix;

    public OffsetManager(String storagePrefix) {
        this.storagePrefix = storagePrefix;
    }

    /**
     * Overwrite the offset for the topic in an external storage.
     *
     * @param topic     - Topic name.
     * @param partition - Partition of the topic.
     * @param offset    - offset to be stored.
     */
    void saveOffsetInExternalStore(String topic, int partition, long offset) {

        try {

            FileWriter writer = new FileWriter(storageName(topic, partition), false);

            BufferedWriter bufferedWriter = new BufferedWriter(writer);
            bufferedWriter.write(offset + "");
            bufferedWriter.flush();
            bufferedWriter.close();

        } catch (Exception e) {
            e.printStackTrace();
            throw new RuntimeException(e);
        }
    }

    /**
     * @return he last offset + 1 for the provided topic and partition.
     */
    long readOffsetFromExternalStore(String topic, int partition) {

        try {

            Stream<String> stream = Files.lines(Paths.get(storageName(topic, partition)));

            return Long.parseLong(stream.collect(Collectors.toList()).get(0)) + 1;

        } catch (Exception e) {
            e.printStackTrace();
        }

        return 0;
    }

    private String storageName(String topic, int partition) {
        return storagePrefix + "-" + topic + "-" + partition;
    }

}
```

### Exactly-once-Kafka Consumer via assign
...

## 幂等性和事务性的原理

## 参考链接
- [如何实现Kafka精确传递一次语义](https://aijishu.com/a/1060000000006710)
- [Kafka Clients (at-most-once, at-least-once, exactly-once and Avro Client)](https://medium.com/@ajmalbabu/kafka-0-9-0-clients-db1f43257d30)