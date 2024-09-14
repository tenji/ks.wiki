# 反应器模式

反应堆软件设计模式是一种事件处理（Event Handling）策略，可以同时响应许多潜在的服务请求。该模式的关键组件是一个事件循环（Event Loop），在单个线程或进程中运行，它对传入请求进行多路分解（demultiplexes）并将它们分派到正确的请求处理程序。

通过依赖基于事件（Event-Based）的机制而不是阻塞 I/O 或多线程（Multi-Threading），反应器可以以最小的延迟处理许多并发 I/O 绑定请求。在服务器端应用程序中需要低延迟和高吞吐量的场景中采用 Reactor 模式，使其成为现代网络框架和 Web 服务器的重要策略。

> Dispatcher, Notifier 和 Reactor 的区别是什么？

Reactor 也称为：

- Dispatcher
- Notifier

> 有哪些开源软件使用了 Reactor 模式？

- Netty：一个异步事件驱动的网络应用程序框架，用于快速开发可维护的高性能协议服务器和客户端；
- Akka：用于在 JVM 上构建并发、分布式和容错应用程序的工具包和运行时；
- Java NIO (New I/O)：提供非阻塞 I/O 操作，允许单个线程管理多个通道（Channels）。
- ...

## 一、结构

### 1.1 类图（静态结构）

![reactor-pattern-class-structure](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/reactor%20pattern/reactor-pattern-class-structure.drawio.png)

- Demultiplexer 监听到句柄（Handle）存在事件时，根据事件类型选择对应的事件处理器来处理；
- EventHandler 获取句柄（Handle）信息，并完成事件处理。

### 1.2 时序图（动态结构）

待补充...

## 二、样例代码（Reactor Pattern in Java NIO）

待补充...

### Selector (demultiplexer)

### Reactor/initiation dispatcher

### Handle

### Event

### Handler

## 优点

- 性能提升：通过有效处理多个同时连接来提高应用程序性能；
- 减少资源消耗：通过使用少量线程处理大量 I/O 操作来减少资源消耗；
- 增强可伸缩性：通过允许应用程序以最少的线程为许多客户端提供服务来增强可伸缩性。

> Reactor 模式为什么可以减少资源消耗？

## 缺点

- 管理状态和事件处理的复杂性增加；
- 调试和维护异步代码可能具有挑战性；
- 确保线程安全和避免竞争条件方面存在潜在困难。

## Thread-Based vs Event-Driven

## Reactor vs Proactor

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
- [Java NIO - Reactor](https://github.com/kasun04/nio-reactor/tree/master)