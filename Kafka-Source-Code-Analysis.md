# Kafka 源码解析

本地编译和运行 Kafka 源码请参考：https://github.com/tenji/ks/wiki/Build-and-run-Kafka-from-source-code

## 一、网络层

1. [Kafka NIO 网络通信模型](https://github.com/tenji/ks/wiki/Kafka-NIO-%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1%E6%A8%A1%E5%9E%8B)

## 二、Client

### 2.1. Kafka Producer

1. Producer 发送模型
2. [Producer Metadata 数据结构与读取、更新策略](https://github.com/tenji/ks/wiki/Producer-Metadata-%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84%E4%B8%8E%E8%AF%BB%E5%8F%96%E3%80%81%E6%9B%B4%E6%96%B0%E7%AD%96%E7%95%A5)

### 2.2. Kafka Consumer

## 三、Server

### 3.1. GroupCoordinator

### 3.2. 日志管理

1. [LogManager 的设计与实现](https://github.com/tenji/ks/wiki/Kafka-LogManager)

### 3.3. Controller

1. Controller 选举及服务启动流程
2. 副本状态机与分区状态机
3. Partition 副本迁移实现
4. Topic 的新建/扩容/删除
5. Broker 上线下线
6. Controller 发送模型
7. LeaderAndIsr 请求的处理

## 四、其它

### 4.1. Exactly Once Delivery and Transactional Messaging

### 4.2. Kafka 中的时间轮（TimingWheel）

## 五、参考链接

- [Kafka 源码分析](https://www.jianshu.com/p/aa274f8fe00f)
- [Kafka 源码分析系列](https://github.com/wangzzu/awesome/issues/7)
- [Kafka 解惑之时间轮（TimingWheel）](https://blog.csdn.net/u013256816/article/details/80697456)
- [GroupCoordinator joingroup 源码解析](https://www.cnblogs.com/dongxiao-yang/p/7463693.html)