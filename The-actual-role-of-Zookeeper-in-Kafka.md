# Kafka 与 Zookeeper 那些事
## 哪些问题利用Zookeeper来解决
## 如果 Zookeeper 挂了会怎样
## 如果删掉了 Zookeeper 的节点会怎样
## Zookeeper 用量估计
## Zookeeper 路径的创建与监听表
|路径|创建者|监听者|类型|
|--------------------|--------------------------|--------------------------------|-------|
|/controller         |各个broker竞争创建         |所有broker全程监控data change    |临时   |
|/controller_epoch   |controller                |无                              |永久   |
|/brokers/ids        |broker启动时检查并确保存在  |controller全程监控child change  |永久   |
|/brokers/ids/{id}   |id对应的broker             |无                              |临时   |
## 参考链接
- [Kafka用Zookeeper所做的那些事](http://www.jianshu.com/p/8f24fb9b7515)