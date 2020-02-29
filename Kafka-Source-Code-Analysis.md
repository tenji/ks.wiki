# Kafka 源码解析

本地编译和运行 Kafka 源码请参考：https://github.com/tenji/ks/wiki/Build-and-run-Kafka-from-source-code

## 一、Client

### 1.1. Kafka Producer

### 1.2. Kafka Consumer

## 二、Server

### 2.1. GroupCoordinator

### 2.2. 日志管理

### 2.3. Controller
1. Controller 选举及服务启动流程
2. 副本状态机与分区状态机
3. Partition 副本迁移实现
4. Topic 的新建/扩容/删除
5. Broker 上线下线
6. Controller 发送模型
7. LeaderAndIsr 请求的处理

## 三、其它
### 3.1. Exactly Once Delivery and Transactional Messaging

### 3.2. Kafka 中的时间轮

## 四、参考链接
- [Kafka源码分析](https://www.jianshu.com/p/aa274f8fe00f)