# Kafka 副本备份机制

## 一、术语定义
- Replica

    副本（Replica），Kafka 分区下有可能有很多个副本用于实现冗余，从而进一步实现高可用，从本质上来讲，Leader, Follower, ISR 都属于不同角色的副本。

- Leader

    响应客户端读写的请求的副本。Leader 会追踪和维护 ISR 中所有 Follower 的滞后状态。如果滞后太多（数量滞后和时间滞后两个维度，可通过`replica.lag.time.max.ms`和`replica.lag.max.message`这两个参数来配置），Leader 会把该副本从 ISR 中移除。被移除 ISR 的副本会一直追赶 Leader。Leader 写入数据后并不会 Commit，只有 ISR 列表中的所有 Folower 同步之后才会 Commit，把滞后的 Follower 移除 ISR 主要是避免写消息延迟。

- Follower

    被动地备份 Leader 副本中的数据，不能响应客户端读写请求。

- ISR (In-Sync Replicas)

    包含了 Leader 副本和所有与 Leader 副本保持同步的 Follower 副本，具体怎么判断是否与 Leader 同步请参考下文。设置 ISR 主要是为了 Broker 宕掉之后，重新选举分区的 Leader 从 ISR 列表中选择（通过配置`unclean.leader.election.enable`参数为`true`也可以强制从非 ISR 中选举分区的 Leader）。

- LEO

    Log End Offset（日志末端位移），记录了该副本底层日志（Log）中下一条消息的位移值。注意是下一条消息！也就是说，如果 LEO = 10，那么表示该副本保存了 10 条消息，位移值范围是 [0, 9]。另外，Leader LEO 和 follower LEO 的更新是有区别的，细节请看下文。

- HW

    High Watermark（水位值），对于同一个副本对象而言，其 HW 值不会大于 LEO 值。小于等于 HW 值的所有消息都被认为是“已备份”的（Replicated）。同理，Leader 副本和 Follower副本的 HW 更新是有区别的，细节请看下文。

我们使用下图来形象化地说明 LEO 和 HW 两者的关系：

![HW vs LEO](https://github.com/tenji/ks/blob/master/wiki/distributed/distributed%20mq/kafka/kafka%20replica%20protocol/HW%20VS%20LEO.png)

上图中，HW 值是 7，表示位移是 0 ~ 7 的所有消息都已经处于“已备份状态”（Committed），而 LEO 值是 15，那么 8 ~ 14 的消息就是尚未完全备份（Fully Replicated）。为什么没有 15？因为刚才说过了，LEO 指向的是下一条消息到来时的位移，故上图使用虚线框表示。我们总说 Consumer 无法消费未提交消息。这句话如果用以上名词来解读的话，应该表述为：Consumer 无法消费分区下 Leader 副本中位移值大于分区 HW 的任何消息。这里需要特别注意分区 HW 就是 Leader 副本的 HW 值。

## 二、High Watermark 机制

既然副本分为 Leader 副本和 Follower 副本，而每个副本又都有 HW 和 LEO，那么它们是怎么被更新的呢？它们更新的机制又有什么区别呢？我们一一来分析下：

## 三、High Watermark 机制可能引起的问题

### 3.1 数据丢失

### 3.2 数据离散

## 四、Leader Epoch（Kafka 0.11.0.0 版本之后引入）

## 参考
- [KIP-101 - Alter Replication Protocol to use Leader Epoch rather than High Watermark for Truncation](https://cwiki.apache.org/confluence/display/KAFKA/KIP-101+-+Alter+Replication+Protocol+to+use+Leader+Epoch+rather+than+High+Watermark+for+Truncation)
- [Kafka High Watermark 与 Leader Epoch 的讨论](https://www.cnblogs.com/huxi2b/p/7453543.html)
- [kafka基本原理介绍，以及重新选举，replica复制机制，isr等](https://blog.csdn.net/dshf_1/article/details/82467558)