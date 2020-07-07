# Kafka 副本备份机制

## 术语定义
- Replica

- Leader 

- Follower

- ISR (In-Sync Replicas)

- Watermark

- LEO

- HW

## Hight Watermark

## Leader Epoch

## 参考
- [KIP-101 - Alter Replication Protocol to use Leader Epoch rather than High Watermark for Truncation](https://cwiki.apache.org/confluence/display/KAFKA/KIP-101+-+Alter+Replication+Protocol+to+use+Leader+Epoch+rather+than+High+Watermark+for+Truncation)
- [Kafka High Watermark 与 Leader Epoch 的讨论](https://www.cnblogs.com/huxi2b/p/7453543.html)
- [kafka基本原理介绍，以及重新选举，replica复制机制，isr等](https://blog.csdn.net/dshf_1/article/details/82467558)