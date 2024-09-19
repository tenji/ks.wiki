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

- Handle

    `Handle`（句柄）标识 OS 管理的资源。这些资源一般包括网络连接，打开的文件，定时器，同步对象等。日志服务器中的句柄标识 socket endpoints, 同步事件多路复用器（Synchronous Event Demultiplexer）在句柄上阻塞，等待事件的发生。日志服务关注的两种类型的事件是连接事件以及读事件，分别代表到来的客户端连接以及日志数据。日志服务器为每一个客户端维护一个独立的连接。每个连接由 socket 句柄表示。

- Synchronous Event Demultiplexer

    `Synchronous Event Demultiplexer`（同步事件多路复用器）在句柄集合上阻塞等待事件的发生。当其中一个句柄可以无阻塞地发起操作时，同步事件多路复用器从阻塞方法返回。一般的 IO 多路复用器是 select，一个由 UNIX 和 WIN32 提供的事件多路复用的系统调用。select 调用指示哪些句柄可以在不阻塞应用程序进程的情况下对其同步调用操作。

- Initiation Dispatcher

    `Initiation Dispatcher`（初始分发器）定义用于注册，取消注册，分发 `Event Handler`（事件处理器）的接口。根本上，同步事件多路复用器（Synchronous Event Demultiplexer）负责等待新事件的发生。当多路复用器检测到新事件时，通知初始分发器回调事件处理器。通常事件包括连接接受事件（connection acceptance events），数据输入输出事件（data input and output events），以及超时事件（timeout events）。

- Event Handler 获取句柄（Handle）信息，并完成事件处理。

    `Event Handler`（事件处理程序）指定一个由钩子方法（hook method）组成的接口，该钩子方法抽象地表示服务特定事件的调度操作。钩子方法必须由应用特定的服务实现。

- Concrete Event Handler

    `Concrete Event Handler`（具体事件处理器）实现钩子方法，同样实现应用中处理这些事件的方法。应用将具体事件处理器注册到初始分发器，用以处理特定类型的事件。每当事件到达，初始分发器回调合适的具体事件处理器的钩子方法。

### 1.2 时序图（动态结构）

![](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/reactor%20pattern/reactor-pattern-seq-structure.webp)

## 二、样例代码（Reactor Pattern in Java NIO）

待补充...

### Selector (demultiplexer)

### Reactor/initiation dispatcher

### Handle

在 Java NIO 范围中，Reactor 模式中的 `Handle` 是以 `SelectionKey` 的形式实现的。更多关于 `SelectionKey`，[传送门]()

### Event

### Handler

## 三、优点

- 性能提升：通过有效处理多个同时连接来提高应用程序性能；
- 减少资源消耗：通过使用少量线程处理大量 I/O 操作来减少资源消耗；
- 增强可伸缩性：通过允许应用程序以最少的线程为许多客户端提供服务来增强可伸缩性。

> Reactor 模式为什么可以减少资源消耗？

主要是**节省了线程的消耗**，因为可以用少量线程处理大量的 I/O 操作，线程是很“贵”的资源，主要体现在：

1. 线程的创建和销毁成本很高。在 Linux 这样的操作系统中，线程本质上就是一个进程，创建和销毁都是重量级的系统函数；
2. 线程本身占用较大内存。像 Java 的线程栈，一般至少分配 512K ~ 1M 的空间，如果系统中的线程数过千，恐怕整个 JVM 的内存都会被吃掉一半；
3. 线程的切换成本是很高的。操作系统发生线程切换的时候，需要保留线程的上下文，然后执行系统调用。如果线程数过高，可能执行线程切换的时间甚至会大于线程执行的时间，这时候带来的表现往往是系统 load 偏高、CPU sy 使用率特别高（超过 20% 以上)，导致系统几乎陷入不可用的状态；
4. 容易造成锯齿状的系统负载。因为系统负载是用活动线程数或 CPU 核心数，一旦线程数量高但外部网络环境不是很稳定，就很容易造成大量请求的结果同时返回，激活大量阻塞线程从而使系统负载压力过大。

## 四、缺点

- 管理状态和事件处理的复杂性增加；
- 调试和维护异步代码可能具有挑战性；
- 确保线程安全和避免竞争条件方面存在潜在困难。

## Thread-Based vs Event-Driven

## Reactor vs Proactor

## 反应器模式 vs 观察者模式

观察者模式与 Reactor 模式非常相似，个人认为，Reactor 模式算是观察者模式的**扩展**。Reactor 模式下，Handle 可以认为是生产者，Event Handler 可以认为是观察者，观察者模式和 Reactor 模式重要的区别在于，Reactor 模式使用中央请求处理程序（Central Request Handler），也就是 Reactor 来将生产者的消息通知给观察者，而观察者模式则让消费者直接与生产者对话。

从以上样例代码以及结构图可以看出来，如果将 Reactor 作为生产者，Event Handler 作为观察者，那就是一个标准的观察者模式。

更多关于观察者模式，[传送门](https://github.com/tenji/ks/wiki/Observer-Design-Pattern)

## ∞、参考链接

- [Reactor pattern](https://en.wikipedia.org/wiki/Reactor_pattern) Wikipedia
- [Scalable IO in Java](https://gee.cs.oswego.edu/dl/cpjslides/nio.pdf) Doug Lea 大师分享的 PPT
- [Reactor Pattern in Java: Mastering Non-blocking Event-Driven Architectures](https://java-design-patterns.com/patterns/reactor/)
- [Java NIO - Reactor](https://github.com/kasun04/nio-reactor/tree/master)
- [reactor-siemens](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf) 论文