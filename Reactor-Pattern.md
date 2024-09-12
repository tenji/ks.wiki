# 反应器模式



> 有哪些开源软件使用了 Reactor 模式？

- Netty：一个异步事件驱动的网络应用程序框架，用于快速开发可维护的高性能协议服务器和客户端；
- Akka：用于在 JVM 上构建并发、分布式和容错应用程序的工具包和运行时；
- Java NIO (New I/O)：提供非阻塞 I/O 操作，允许单个线程管理多个通道（Channels）。
- ...

## 结构

### 类图（静态结构）

### 时序图（动态结构）

## 样例代码

## 优点

## 缺点

## Thread-Based vs Event-Driven

## 反应器模式 vs 观察者模式

Reactor 使用观察者模式来处理事件，其中事件处理程序会收到更改通知。

- 观察者模式与 Reactor 设计模式非常相似；
- Reactor 设计模式将事件分解为多路复用（将单个流分解为多个流），并将它们分派给注册的对象处理程序；
- 观察者模式只处理单个事件源（即具有多个订阅者的单个发布者），而反应器模式处理多个事件源（即具有多个订阅者的多个发布者）；
- 观察者模式的目的是定义一对多的依赖关系，以便当一个对象（即发布者）改变其状态时，它的所有依赖者（即它的所有订阅者）都会得到通知并相应地更新；
- Java NIO 使用的是反应器模式（非阻塞或 new IO）

更多关于观察者模式，[传送门](https://github.com/tenji/ks/wiki/Observer-Design-Pattern)

## ∞、参考链接

- [Reactor pattern](https://en.wikipedia.org/wiki/Reactor_pattern) Wikipedia
- [Scalable IO in Java](https://gee.cs.oswego.edu/dl/cpjslides/nio.pdf) Doug Lea 大师分享的 PPT
- [Reactor Pattern in Java: Mastering Non-blocking Event-Driven Architectures](https://java-design-patterns.com/patterns/reactor/)