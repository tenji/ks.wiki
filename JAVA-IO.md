# JAVA IO
IO有内存IO、*网络IO*和*磁盘IO*三种，通常我们说的IO指的是后两者（网络IO把磁盘换做网卡即可）。

## Terminologies
> - 同步IO（Synchronous I/O）：A synchronous I/O operation causes the requesting process to be blocked until that I/O operation completes.
> - 异步IO（Asynchronous I/O）：An asynchronous I/O operation does not cause the requesting process to be blocked.
> - 阻塞IO（Blocking I/O）：
> - 非阻塞IO（Non-Blocking I/O）：
## 一、IO模型
对于一个network IO (这里我们以read举例)，它会涉及到两个系统对象，一个是调用这个IO的Process (or Thread)，另一个就是系统内核(Kernel)。当一个read操作发生时，它会经历**两个阶段**（阶段一由操作系统决定，阶段二由用户程序决定？？？）：

    1. 等待Kernel准备好数据 （Waiting for the data to be ready）

    2. Process将数据从Kernel拷贝到Process中（Copying the data from the kernel to the process）
#### 1. 阻塞IO（Blocking IO）
![](https://github.com/tenji/ks/blob/master/wiki/network%20programming/io/bio.png)

去餐馆吃饭，点一个自己最爱吃的盖浇饭，然后在原地等着一直到盖浇饭做好，自己端到餐桌就餐。这就是典型的阻塞IO。当厨师给你做饭的时候，你需要一直在那里等着。

Netty包的`Socket`类中定义的`recvFrom`方法：

    private static native DatagramSocketAddress recvFrom(
            int fd, ByteBuffer buf, int pos, int limit) throws IOException;

阻塞IO模式下，阶段一和阶段二都是Blocked的。
#### 2. 非阻塞IO（Non-Blocking IO）
![](https://github.com/tenji/ks/blob/master/wiki/network%20programming/io/nio.png)

接着上面的例子，你每次点完饭就在那里等着，突然有一天你发现自己真傻。于是，你点完之后，就回桌子那里坐着，然后估计差不多了，就问老板饭好了没，如果好了就去端，没好的话就等一会再去问，依次循环直到饭做好。这就是非阻塞IO。

这种方式在编程中对socket设置`O_NONBLOCK`即可。但此方式仅仅针对网络IO有效，对磁盘IO并没有作用。因为**本地文件IO就没有被认为是阻塞的**，我们所说的网络IO的阻塞是因为网路IO有无限阻塞的可能，而本地文件除非是被锁住，否则是不可能无限阻塞的，因此只有锁这种情况下，`O_NONBLOCK`才会有作用。而且，磁盘IO时要么数据在内核缓冲区中直接可以返回，要么需要调用物理设备去读取，这时候进程的其他工作都需要等待。因此，后续的IO复用和信号驱动IO对文件IO也是没有意义的。

非阻塞IO模式下，阶段一是Non-Blocked，而阶段二是Blocked的。
#### 3. IO多路复用（IO Multiplexing，事件驱动IO）
![](https://github.com/tenji/ks/blob/master/wiki/network%20programming/io/mulio.png)

##### select
##### poll
##### epoll

IO多路复用模式下，阶段一是Non-Blocked，而阶段二是Blocked的。
#### 4. 信号驱动IO
![](https://github.com/tenji/ks/blob/master/wiki/network%20programming/io/sigio.png)
#### 5. 异步IO（Asynchronous I/O）
![](https://github.com/tenji/ks/blob/master/wiki/network%20programming/io/aio.png)

Linux 上没有，Windows 上对应的是 IOCP。

异步IO模式下，阶段一和阶段二都是Non-Blocked的。

按照上面的定义，之前所述的**Blocking IO，Non-Blocking IO，IO multiplexing都属于Synchronous IO**。

有人可能会说，Non-Blocking IO并没有被Blocked啊。这里有个非常“狡猾”的地方，定义中所指的”IO operation”是指真实的IO操作，就是例子中的`recvfrom`这个System Call。Non-Blocking IO在执行`recvfrom`这个System Call的时候，如果Kernel的数据没有准备好，这时候不会Block进程。但是，当kernel中数据准备好的时候，`recvfrom`会将数据从Kernel拷贝到用户内存中，这个时候进程是被Blocked了，在这段时间内，进程是被Block的。而Asynchronous IO则不一样，当进程发起IO 操作之后，就直接返回再也不理睬了，直到Kernel发送一个信号，告诉进程说IO完成。在这整个过程中，进程完全没有被Block。

## 二、网络编程模型
#### 2.1. BIO
#### 2.2. NIO
#### 2.3. AIO
#### 2.4. 模型对比

## 三、网络IO的设计模式

#### 3.1 Reactor 模式
主动模式，所谓主动，是指应用程序不断去轮询，问操作系统，IO是否就绪。Linux 下的`select/poll/epoll`就属于主动模式，需要应用程序中有个循环，一直去 poll。在这种模式下，实际的IO操作还是应用程序做的。

#### 3.2 Preactor模式
被动模式，你把`read/write`全部交给操作系统，实际的IO操作由操作系统完成，完成之后，再 Callback 你的应用程序。Windows 下的 IOCP 就属于这种模式，再比如 C++ Boost 中的 Asio 库，就是典型的 Proactor 模式。

## 四、epoll 编程模型 - 3个阶段
待更新...

## 五、LT & ET 模式
在 Linux 平台上，Java NIO 就是基于`epoll`来实现的。所有基于`epoll`的框架，都有3个阶段：
1. 注册事件（connect, accept, read, write）
2. 轮询IO是否就绪
3. 执行实际IO操作。

下面的代码展示了在 Linux 下，用 C语言`epoll`编程的基本框架：
```C
// 阶段1： 调用epoll_ctl(xx) 注册事件

for( ; ; )
    {
        nfds = epoll_wait(epfd,events,20,500);     //阶段2：轮询所有的socket

        for(i=0;i<nfds;++i)  // 处理轮询结果
        {
            if(events[i].data.fd==listenfd) // accept事件就绪
            {
                connfd = accept(listenfd,(sockaddr *)&clientaddr, &clilen); // 阶段3：执行实际的IO操作，accept
                ev.data.fd=connfd;
                ev.events=EPOLLIN|EPOLLET;
                epoll_ctl(epfd,EPOLL_CTL_ADD,connfd,&ev); // 回到阶段1：重新注册
            }
            else if( events[i].events&EPOLLIN )  // 读就绪
            {
                n = read(sockfd, line, MAXLINE)) < 0    // 阶段3：执行实际的io操作
                ev.data.ptr = md;     
                ev.events=EPOLLOUT|EPOLLET;
                epoll_ctl(epfd,EPOLL_CTL_MOD,sockfd,&ev); // 回到阶段1：重新注册事件
            }
            else if(events[i].events&EPOLLOUT) // 写就绪
            {
                struct myepoll_data* md = (myepoll_data*)events[i].data.ptr;    
                sockfd = md->fd;
                send( sockfd, md->ptr, strlen((char*)md->ptr), 0 );        // 阶段3： 执行实际的io操作
                ev.data.fd=sockfd;
                ev.events=EPOLLIN|EPOLLET;
                epoll_ctl(epfd,EPOLL_CTL_MOD,sockfd,&ev); // 回到阶段1，重新注册事件
            }
            else
            {
                // 其他的处理
            }
        }
    }
```

同样， Java NIO 中的`Selector`同样有以下3个阶段，下面把`Selector`和`epoll`的使用做个对比：

可以看到，两者只是写法不同，同样的， 都有这3个阶段。

下面的表格展示了connect, accept, read, write 这4种事件，分别在这3个阶段对应的函数：

## 参考链接
- [JAVA 中BIO,NIO,AIO的理解](http://qindongliang.iteye.com/blog/2018539)
- [IO - 同步，异步，阻塞，非阻塞 （亡羊补牢篇）](http://blog.csdn.net/historyasamirror/article/details/5778378)
- [也谈IO模型](http://www.rowkey.me/blog/2016/01/18/io-model/#%E5%8F%82%E8%80%83%E8%B5%84%E6%96%99)
- [Kafka源码深度解析－序列3 －Producer －Java NIO](https://blog.csdn.net/chunlongyu/article/details/52636762)