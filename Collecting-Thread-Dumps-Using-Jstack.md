# 使用Jstack分析线程快照
*   [Java线程的背景信息](#Java线程的背景信息)
    *   [线程同步](#线程同步)
    *   [线程状态](#线程状态)
    *   [线程类型](#县城类型)
*   [获取线程快照](#获取线程快照)
    *   [jstack](#jstack)
    *   [线程快照中的线程信息](#线程快照中的线程信息)
*   [问题排查场景](#问题排查场景)
*   [让分析线程堆变得更容易的编码方法](#让分析线程堆变得更容易的编码方法)

JVM线程转储（JVM Thread Dump）是在指定时间获取的线程快照，它可以提供所有创建的Java线程的完整列表。
<h2 id="Java线程的背景信息">Java线程的背景信息</h2>

<h4 id="线程同步">线程同步（Thread Synchronization）</h4>

一个线程可以和其它线程同时被处理。 为了确保多线程尝试使用共享资源时的兼容性，使用线程同步（Thread Synchronization）可以保证共享资源同时只能被一个线程访问。

Java上的线程同步可以使用**monitor**（监视器、检视锁）完成。 每个Java对象都有一个监视器。监视器只能由一个线程拥有。如果一个线程想获取其它线程已经获取的监视器，它需要在等待队列（wait queue）中等待，直到其他线程释放其监视器。

获取线程`monitor`的方法：

1. 执行该对象的同步方法

        public synchronize a () {}
2. 执行该对象的同步块

        synchronize(obj) {}
3. 执行某个类的静态同步方法

        public static synchronize b() {}
<h4 id="线程状态">线程状态（Thread Status）</h4>

为了分析线程转储，你需要知道线程都有哪些状态。线程的状态在`java.lang.Thread.State`中声明。

- **NEW**: The thread is created but has not been processed yet.
- **RUNNABLE**: The thread is occupying the CPU and processing a task. (It may be in WAITING status due to the OS's resource distribution.)
- **BLOCKED**: The thread is waiting for a different thread to release its lock in order to get the monitor lock.
- **WAITING**: The thread is waiting by using a wait, join or park method.
- **TIMED_WAITING**: The thread is waiting by using a sleep, wait, join or park method. (The difference from WAITING is that the maximum waiting time is specified by the method parameter, and WAITING can be relieved by time as well as external changes.) 
- **TERMINATED**:  The thread has completed execution.
<h4 id="线程类型">线程类型（Thread Type）</h4>

Java线程可以分为两种：
1. daemon threads（守护线程）
2. and non-daemon threads（用户线程）

当没有其他用户线程时，守护线程将停止工作。 即使你在启动JVM时不创建任何线程，Java应用程序也将默认创建多个线程。大多数是守护线程，主要用于处理垃圾收集或JMX等任务。

运行`static void main(String [] args)`方法的线程被创建为用户线程，当该线程停止工作时，所有其他守护线程也将停止。（运行此主方法的线程被称为**VM thread in HotSpot VM**）

<h2 id="获取线程快照">获取线程快照</h2>

<h4 id="jstack">使用jstack</h4>

使用`jstack`获取线程快照的命令：

`$ jstack -f [pid]`
<h4 id="线程快照中的线程信息">线程快照中的线程信息</h4>

<h2 id="问题排查场景"></h2>

<h4 id="CPU使用率过高">CPU使用率过高</h4>

<h4 id="处理性能异常低下">处理性能异常低下</h4>

<h2 id="让分析线程堆变得更容易的编码方法">让分析线程堆变得更容易的编码方法</h2>

#### 给线程命名（Naming Threads）
## 注意事项
- Linux下，执行`jstack`命令的用户需和进程启动用户一致；
## 参考链接
[Collecting Thread Dumps Using Jstack utility](http://middlewaremagic.com/weblogic/?p=2281)

[How to Analyze Java Thread Dumps](https://dzone.com/articles/how-analyze-java-thread-dumps "DZone")

[JVM: How to analyze Thread Dump](https://www.javacodegeeks.com/2012/03/jvm-how-to-analyze-thread-dump.html "Java Code Geeks")

[How to analyze Thread Dump – part 1](http://javaeesupportpatterns.blogspot.sg/2011/11/how-to-analyze-thread-dump-part-1.html)

[How to analyze Thread Dump – Part2: JVM Overview](http://javaeesupportpatterns.blogspot.sg/2012/01/how-to-analyze-thread-dump-part2-jvm.html)

[How to analyze Thread Dump – Part 3: HotSpot VM](http://javaeesupportpatterns.blogspot.sg/2012/02/how-to-analyze-thread-dump-part-3.html)

[How to analyze Thread Dump – Part 4: IBM VM](http://javaeesupportpatterns.blogspot.sg/2012/06/how-to-analyze-thread-dump-part-4-ibm.html)