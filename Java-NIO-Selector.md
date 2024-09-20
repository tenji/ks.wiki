# Java NIO Selector

Java NIO 选择器是一个组件，它可以检查一个或多个 **Java NIO Channels** 实例，并确定哪些通道已准备好用于例如读（reading）或写（writing）。这样，单个线程可以管理多个通道，从而管理多个网络连接。

> Selector 相当于 Reactor 模式中的什么角色？

Selector 相当于 Reactor 模式中多路复用器（Demultiplexer）的角色，职责是在句柄（Handle）集合上阻塞等待事件的发生，当检测到新事件时，通知初始分发器回调事件处理器。更多关于 Reactor 模式，[传送门](https://github.com/tenji/ks/wiki/Reactor-Pattern)

## 一、为什么使用选择器？

仅使用单个线程来处理多个通道的优点是需要更少的线程来处理通道。实际上，你可以仅使用一个线程来处理所有通道。对于操作系统来说，线程之间的切换是昂贵的，并且每个线程也会占用操作系统中的一些资源（内存）。因此，使用的线程越少越好。

## 二、创建选择器

可以通过调用 `Selector.open()` 方法创建一个选择器，如下所示：

```Java
Selector selector = Selector.open();
```

## 三、注册通道（Channels）

为了将 Channel 与 Selector 一起使用，你必须向 Selector 注册 Channel。这是使用 `SelectableChannel.register()` 方法完成的，如下所示：

```Java
channel.configureBlocking(false);

SelectionKey key = channel.register(selector, SelectionKey.OP_READ);
```

## SelectionKey

当你向 Selector 注册 Channel 时，register() 方法会返回 SelectionKey 对象。SelectionKey 一直有效，直到通过调用它的 `cancel` 方法、关闭它的通道或关闭它的选择器来取消它。取消 Key 不会立即将其从其选择器中删除；而是将其添加到选择器的取消键集（cancelled-key set）中，以便在下一次选择操作中删除。可以通过调用 Key 的 `isValid` 方法来测试 Key 的有效性。

这个 SelectionKey 对象包含下面一些属性：

- The interest set
- The ready set
- The Channel
- The Selector
- An attached object (optional)

### The interest set

### The ready set

### The Channel

### The Selector

### An attached object (optional)

> SelectionKey 相当于 Reactor 模式中的什么角色？

Channels 相当于 Reactor 模式中的句柄（Handle）的角色？SelectionKey 句柄（Handle）事件载体的角色吗？

## 代码示例

```Java
Selector selector = Selector.open();
channel.configureBlocking(false);
SelectionKey key = channel.register(selector, SelectionKey.OP_READ);

while(true) {

    int readyChannels = selector.selectNow();
    
    if(readyChannels == 0) 
        continue;
    
    Set<SelectionKey> selectedKeys = selector.selectedKeys();

    Iterator<SelectionKey> keyIterator = selectedKeys.iterator();

    while(keyIterator.hasNext()) {
        SelectionKey key = keyIterator.next();

        if(key.isAcceptable()) {
            // a connection was accepted by a ServerSocketChannel.
        } else if (key.isConnectable()) {
            // a connection was established with a remote server.
        } else if (key.isReadable()) {
            // a channel is ready for reading
        } else if (key.isWritable()) {
            // a channel is ready for writing
        }

        keyIterator.remove();
    }
}
```

## ∞、参考链接

- [Java NIO Selector](https://jenkov.com/tutorials/java-nio/selectors.html)