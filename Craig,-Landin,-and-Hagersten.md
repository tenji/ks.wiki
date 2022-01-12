# CLH (Craig, Landin, and Hagersten)

### 基本概念

AQS 内部维护着一个 FIFO 的队列，即 CLH 队列。AQS 的同步机制就是依靠 CLH 队列实现的。CLH 队列是 FIFO 的双端双向队列，实现**公平锁**。头节点是一个获取同步状态成功的节点。线程通过 AQS 获取锁失败，就会将线程封装成一个 Node 节点，插入队列尾。当有线程释放锁时，后唤醒头节点的 next 节点（第二个节点）尝试占用锁。

### 队列结构

### Node 对象

CLH 队列由 Node 对象组成，Node 是 AQS 中的内部类。

```Java
static final class Node {
    // 节点分为两种模式： 共享式和独占式
    // 共享式
    static final Node SHARED = new Node();
    // 独占式
    static final Node EXCLUSIVE = null;

    // 等待线程超时或者被中断、需要从同步队列中取消等待（也就是放弃资源的竞争），此状态不会在改变
    static final int CANCELLED = 1;
    // 后继节点会处于等待状态，当前节点线程如果释放同步状态或者被取消则会通知后继节点线程，使后继节点线程的得以运行
    static final int SIGNAL = -1;
    // 节点在等待队列中，线程在等待在 Condition 上，其他线程对 Condition 调用 singnal() 方法后，该节点加入到同步队列中
    static final int CONDITION = -2;
    // 表示下一次共享式获取同步状态的时会被无条件的传播下去
    static final int PROPAGATE = -3;

    // 等待状态
    volatile int waitStatus;

    // 前驱节点
    volatile Node prev;

    // 后继节点
    volatile Node next;

    // 获取同步状态的线程
    volatile Thread thread;

    // 链接下一个等待状态
    Node nextWaiter;
    
    // 下面一些方法就不贴了
}
```

### 入列操作

### 出列操作

### 参考链接

- [J.U.C|同步队列（CLH）](https://segmentfault.com/a/1190000018948010)
- [JUC之AQS中的CLH队列](https://wujiazhen2.github.io/2018/08/16/JUC%E4%B9%8BAQS%E4%B8%AD%E7%9A%84CLH%E9%98%9F%E5%88%97/)

