# Flink Kafka Connector 源码解析

版本：1.13.0

地址：https://github.com/apache/flink/tree/release-1.13.0

## 一、Flink Kafka Consumer 源码

### 1.1 类图

Flink Kafka Consumer 继承了 `FlinkKafkaConsumerBase` 抽象类，而 `FlinkKafkaConsumerBase` 抽象类又继承了 `RichParallelSourceFunction`，所以要实现一个自定义的 Source 时，有两种实现方式：一种是通过实现 SourceFunction 接口来自定义并行度为 1 的数据源；另一种是通过实现 ParallelSourceFunction 接口或者继承 RichParallelSourceFunction 来自定义具有并行度的数据源。FlinkKafkaConsumer 的继承关系如下图所示：

### 1.2 FlinkKafkaConsumerBase 的 `open` 方法

函数的初始化方法，继承自接口 `RichFunction`。它在实际工作方法（如映射或连接）之前调用，因此适合一次性设置工作。传递给函数的配置对象可用于配置和初始化。该配置包含程序组合中在函数上配置的所有参数。

1. 确定 Offset 的提交模式：

    offsetCommitMode 有三种，ON_CHECKPOINTS, KAFKA_PERIODIC, DISABLED，如果打开 checkpoint，offest 会记录在 snapshot 中，否则 offset 会定期提交到 kafka topic，如果是 disabled，就不会提交 offset。

    ```Java
    // determine the offset commit mode
    this.offsetCommitMode =
            OffsetCommitModes.fromConfiguration(
                    getIsAutoCommitEnabled(),
                    enableCommitOnCheckpoints,
                    ((StreamingRuntimeContext) getRuntimeContext()).isCheckpointingEnabled());
    ```

2. 创建分区发现器（partitionDiscoverer），用于自动获取新分区：

    ```Java
    // create the partition discoverer
    this.partitionDiscoverer =
            createPartitionDiscoverer(
                    topicsDescriptor,
                    getRuntimeContext().getIndexOfThisSubtask(),
                    getRuntimeContext().getNumberOfParallelSubtasks());
    ```

3. 开启分区发现器，其实本质就是根据 Kafka 的配置信息，初始化一个 Kafka 消费者：

    ```Java
    this.partitionDiscoverer.open();

    public void open() throws Exception {
        closed = false;
        initializeConnections();
    }

    @Override
    protected void initializeConnections() {
        this.kafkaConsumer = new KafkaConsumer<>(kafkaProperties);
    }
    ```

4. 为每个 SubTask 分配消费的 Topic 以及对应分区

    ```Java
    final List<KafkaTopicPartition> allPartitions = partitionDiscoverer.discoverPartitions();
    ```

    discoverPartitions 方法

    ```Java
    public List<KafkaTopicPartition> discoverPartitions() throws WakeupException, ClosedException {
        if (!closed && !wakeup) {
            try {
                List<KafkaTopicPartition> newDiscoveredPartitions;
    
                // (1) get all possible partitions, based on whether we are subscribed to fixed
                // topics or a topic pattern
                // 判断 topic 是否是固定的 topic，如果是固定 topic，则直接获取对应 topic 分区的元数据信息，
                // 如果是正则表达式，则获取所有 topic，然后进行正则匹配，未匹配的 topic 会被移除，
                // 匹配上的 topic 也会获取每个 topic 对应分区的元数据信息
                if (topicsDescriptor.isFixedTopics()) {
                    newDiscoveredPartitions =
                            getAllPartitionsForTopics(topicsDescriptor.getFixedTopics());
                } else {
                    List<String> matchedTopics = getAllTopics();
    
                    // retain topics that match the pattern
                    Iterator<String> iter = matchedTopics.iterator();
                    while (iter.hasNext()) {
                        if (!topicsDescriptor.isMatchingTopic(iter.next())) {
                            iter.remove();
                        }
                    }
    
                    if (matchedTopics.size() != 0) {
                        // get partitions only for matched topics
                        newDiscoveredPartitions = getAllPartitionsForTopics(matchedTopics);
                    } else {
                        newDiscoveredPartitions = null;
                    }
                }
    
                // (2) eliminate partition that are old partitions or should not be subscribed by
                // this subtask
                // 如果查询到的分区信息为空（可能是订阅的 Topic 不存在等），就抛出异常提示找不到任何分区信息
                if (newDiscoveredPartitions == null || newDiscoveredPartitions.isEmpty()) {
                    throw new RuntimeException(
                            "Unable to retrieve any partitions with KafkaTopicsDescriptor: "
                                    + topicsDescriptor);
                } else {
                    // 校验此 SubTask 是否应该订阅此 Topic 对应的分区
                    Iterator<KafkaTopicPartition> iter = newDiscoveredPartitions.iterator();
                    KafkaTopicPartition nextPartition;
                    while (iter.hasNext()) {
                        nextPartition = iter.next();
                        if (!setAndCheckDiscoveredPartition(nextPartition)) {
                            iter.remove();
                        }
                    }
                }
    
                // 返回新发现的 SubTask 应该订阅的 Topic 以及对应分区
                return newDiscoveredPartitions;
            } catch (WakeupException e) {
                // the actual topic / partition metadata fetching methods
                // may be woken up midway; reset the wakeup flag and rethrow
                wakeup = false;
                throw e;
            }
        } else if (!closed && wakeup) {
            // may have been woken up before the method call
            wakeup = false;
            throw new WakeupException();
        } else {
            throw new ClosedException();
        }
    }
    ```

5. 初始化 Topic 对应的分区和该分区要开始读取的起始偏移量信息,保存到 subscribedPartitionsToStartOffsets：

    ```Java
    // 是否有可恢复的 State 信息
    if (restoredState != null) {
        // 遍历分区信息，如果该分区的 restoredState 不存在，则默认该分区从最早的 offset 开始读取
        for (KafkaTopicPartition partition : allPartitions) {
            if (!restoredState.containsKey(partition)) {
                restoredState.put(partition, KafkaTopicPartitionStateSentinel.EARLIEST_OFFSET);
            }
        }
    
        for (Map.Entry<KafkaTopicPartition, Long> restoredStateEntry :
                restoredState.entrySet()) {
            // seed the partition discoverer with the union state while filtering out
            // restored partitions that should not be subscribed by this subtask
            // 判断该 subtask 的索引和这个分区分配给的 subtask 索引是否一样，
            // 一样就把分区和要读取的开始位置信息记录到 subscribedPartitionsToStartOffsets 中
            if (KafkaTopicPartitionAssigner.assign(
                            restoredStateEntry.getKey(),
                            getRuntimeContext().getNumberOfParallelSubtasks())
                    == getRuntimeContext().getIndexOfThisSubtask()) {
                subscribedPartitionsToStartOffsets.put(
                        restoredStateEntry.getKey(), restoredStateEntry.getValue());
            }
        }
    
        // 判断是否要过滤不匹配的 topic 信息（通过配置项配置），是的话，
        // 就过滤掉 subscribedPartitionsToStartOffsets 不匹配的分区信息
        if (filterRestoredPartitionsWithCurrentTopicsDescriptor) {
            subscribedPartitionsToStartOffsets
                    .entrySet()
                    .removeIf(
                            entry -> {
                                if (!topicsDescriptor.isMatchingTopic(
                                        entry.getKey().getTopic())) {
                                    LOG.warn(
                                            "{} is removed from subscribed partitions since it is no longer associated with topics descriptor of current execution.",
                                            entry.getKey());
                                    return true;
                                }
                                return false;
                            });
        }
    
        LOG.info(
                "Consumer subtask {} will start reading {} partitions with offsets in restored state: {}",
                getRuntimeContext().getIndexOfThisSubtask(),
                subscribedPartitionsToStartOffsets.size(),
                subscribedPartitionsToStartOffsets);
    } else {
        // use the partition discoverer to fetch the initial seed partitions,
        // and set their initial offsets depending on the startup mode.
        // for SPECIFIC_OFFSETS and TIMESTAMP modes, we set the specific offsets now;
        // for other modes (EARLIEST, LATEST, and GROUP_OFFSETS), the offset is lazily
        // determined
        // when the partition is actually read.
        // 如果没有要恢复的 State 信息，首先判断启动模式
        switch (startupMode) {
            // SPECIFIC_OFFSETS 模式下，specificStartupOffsets 为空就抛异常
            case SPECIFIC_OFFSETS:
                if (specificStartupOffsets == null) {
                    throw new IllegalStateException(
                            "Startup mode for the consumer set to "
                                    + StartupMode.SPECIFIC_OFFSETS
                                    + ", but no specific offsets were specified.");
                }
    
                // 如果不为空，则遍历分区信息
                for (KafkaTopicPartition seedPartition : allPartitions) {
                    Long specificOffset = specificStartupOffsets.get(seedPartition);
                    if (specificOffset != null) {
                        // since the specified offsets represent the next record to read, we
                        // subtract
                        // it by one so that the initial state of the consumer will be correct
                        // 如果 specificStartupOffsets 存在该分区，
                        // 就把 offset 设置成 specificOffset 减一，因为这个值代表需要读的下一条记录
                        subscribedPartitionsToStartOffsets.put(
                                seedPartition, specificOffset - 1);
                    } else {
                        // default to group offset behaviour if the user-provided specific
                        // offsets
                        // do not contain a value for this partition
                        // 如果不存在就用默认使用消费组的 offset
                        subscribedPartitionsToStartOffsets.put(
                                seedPartition, KafkaTopicPartitionStateSentinel.GROUP_OFFSET);
                    }
                }
    
                break;
            case TIMESTAMP:
                // TIMESTAMP 模式，如果 startupOffsetsTimestamp 为空，就抛异常
                if (startupOffsetsTimestamp == null) {
                    throw new IllegalStateException(
                            "Startup mode for the consumer set to "
                                    + StartupMode.TIMESTAMP
                                    + ", but no startup timestamp was specified.");
                }
    
                // 如果不为空，则遍历分区，通过时间戳获取对应的 offset 信息，如果
                // 获取不到对应的 offset，则默认使用最新的 offset
                for (Map.Entry<KafkaTopicPartition, Long> partitionToOffset :
                        fetchOffsetsWithTimestamp(allPartitions, startupOffsetsTimestamp)
                                .entrySet()) {
                    subscribedPartitionsToStartOffsets.put(
                            partitionToOffset.getKey(),
                            (partitionToOffset.getValue() == null)
                                    // if an offset cannot be retrieved for a partition with the
                                    // given timestamp,
                                    // we default to using the latest offset for the partition
                                    ? KafkaTopicPartitionStateSentinel.LATEST_OFFSET
                                    // since the specified offsets represent the next record to
                                    // read, we subtract
                                    // it by one so that the initial state of the consumer will
                                    // be correct
                                    : partitionToOffset.getValue() - 1);
                }
    
                break;
            default:
                for (KafkaTopicPartition seedPartition : allPartitions) {
                    subscribedPartitionsToStartOffsets.put(
                            seedPartition, startupMode.getStateSentinel());
                }
        }
    
        // 如果 subscribedPartitionsToStartOffsets 不为空，则根据本不同的启动模式，打印提示信息，
        // 其中 SPECIFIC_OFFSETS 模式下，有按照消费 offset 进行读取的会单独打印提示信息，
        // 如果为空就打印信息提示未找到分区的 offset 信息
        if (!subscribedPartitionsToStartOffsets.isEmpty()) {
            switch (startupMode) {
                case EARLIEST:
                    LOG.info(
                            "Consumer subtask {} will start reading the following {} partitions from the earliest offsets: {}",
                            getRuntimeContext().getIndexOfThisSubtask(),
                            subscribedPartitionsToStartOffsets.size(),
                            subscribedPartitionsToStartOffsets.keySet());
                    break;
                case LATEST:
                    LOG.info(
                            "Consumer subtask {} will start reading the following {} partitions from the latest offsets: {}",
                            getRuntimeContext().getIndexOfThisSubtask(),
                            subscribedPartitionsToStartOffsets.size(),
                            subscribedPartitionsToStartOffsets.keySet());
                    break;
                case TIMESTAMP:
                    LOG.info(
                            "Consumer subtask {} will start reading the following {} partitions from timestamp {}: {}",
                            getRuntimeContext().getIndexOfThisSubtask(),
                            subscribedPartitionsToStartOffsets.size(),
                            startupOffsetsTimestamp,
                            subscribedPartitionsToStartOffsets.keySet());
                    break;
                case SPECIFIC_OFFSETS:
                    LOG.info(
                            "Consumer subtask {} will start reading the following {} partitions from the specified startup offsets {}: {}",
                            getRuntimeContext().getIndexOfThisSubtask(),
                            subscribedPartitionsToStartOffsets.size(),
                            specificStartupOffsets,
                            subscribedPartitionsToStartOffsets.keySet());
    
                    List<KafkaTopicPartition> partitionsDefaultedToGroupOffsets =
                            new ArrayList<>(subscribedPartitionsToStartOffsets.size());
                    for (Map.Entry<KafkaTopicPartition, Long> subscribedPartition :
                            subscribedPartitionsToStartOffsets.entrySet()) {
                        if (subscribedPartition.getValue()
                                == KafkaTopicPartitionStateSentinel.GROUP_OFFSET) {
                            partitionsDefaultedToGroupOffsets.add(subscribedPartition.getKey());
                        }
                    }
    
                    if (partitionsDefaultedToGroupOffsets.size() > 0) {
                        LOG.warn(
                                "Consumer subtask {} cannot find offsets for the following {} partitions in the specified startup offsets: {}"
                                        + "; their startup offsets will be defaulted to their committed group offsets in Kafka.",
                                getRuntimeContext().getIndexOfThisSubtask(),
                                partitionsDefaultedToGroupOffsets.size(),
                                partitionsDefaultedToGroupOffsets);
                    }
                    break;
                case GROUP_OFFSETS:
                    LOG.info(
                            "Consumer subtask {} will start reading the following {} partitions from the committed group offsets in Kafka: {}",
                            getRuntimeContext().getIndexOfThisSubtask(),
                            subscribedPartitionsToStartOffsets.size(),
                            subscribedPartitionsToStartOffsets.keySet());
            }
        } else {
            LOG.info(
                    "Consumer subtask {} initially has no partitions to read from.",
                    getRuntimeContext().getIndexOfThisSubtask());
        }
    }
    ```

6. 反序列化器初始化工作：

    ```Java
    this.deserializer.open(
            RuntimeContextInitializationContextAdapters.deserializationAdapter(
                    getRuntimeContext(), metricGroup -> metricGroup.addGroup("user")));
    ```

### 1.3 FlinkKafkaConsumerBase 的 `run` 方法

启动 Source，继承自接口 `SourceFunction`。

### 1.4 FlinkKafkaConsumerBase 的 `initializeState` 方法

### 1.5 FlinkKafkaConsumerBase 的 `snapshotState` 方法

### 1.6 FlinkKafkaConsumerBase 的 `notifyCheckpointComplete` 方法

## 二、Flink Kafka Producer 源码