# JVM内存模型
Java虚拟机在执行Java程序的过程中会把它管理的内存划分为若干个不同的数据区域。


![](https://github.com/tenji/ks/blob/master/wiki/jvm/jvm%20memory%20model/jvm-memory-model.jpg)
## 程序计数器（Program Counter Register）
每个JVM线程都有自己的程序计数器。 在任何时候，每个JVM线程正在执行一个方法的代码，即该线程的当前方法。在JVM的概念模型里，字节码解释器工作时就是通过改变这个计数器的值来选取下一条需要执行的字节码指令。

由于JVM的多线程是通过线程轮流切换并分配处理器执行时间的方式来实现的，为了在线程切换后能恢复到正确的执行位置，每条线程都需要有一个独立的程序计数器，独立存储，互不影响。所以，程序计数器是**线程私有**的内存区域。

由于Java应用程序可以包含一些Native代码（例如，使用Native库），因此Native和非Native方法计数器的存储内容不停。如果线程执行的是一个Java方法，计数器记录的是正在执行的虚拟机字节码指令的地址；如果线程执行的是一个Native方法，计数器的值为空。

> Java虚拟机规范中唯一一个没有规定任何OutOfMemoryError情况的区域。
## 虚拟机栈（JAVA VM Stack）
Java虚拟机栈描述的是Java方法执行的内存模型：每个方法执行的同时会创建一个栈帧（Stack Frame），栈帧用于存储局部变量表、操作数栈、动态链接、方法出口等信息。每个方法从调用直至执行完成的过程，就对应着一个栈帧在虚拟机栈中入栈到出栈的过程。


![](https://github.com/tenji/ks/blob/master/wiki/jvm/jvm%20memory%20model/stack-frame.png)

跟程序计数器一样，Java虚拟机栈也是**线程私有**的，它的生命周期与线程相同。

我们常说的堆内存（Heap）和栈内存（Stack）中的栈指的就是虚拟机栈，或者说是虚拟机栈中的局部变量表部分。

局部变量表存放了编译器可知的各种**基本数据类型**、**对象引用类型**（指向对象起始地址的引用指针，或指向代表对象的句柄）和**returnAddress类型**（指向了一条字节码指令的地址）。

局部变量表所需的内存空间在编译时期完成分配，当进入一个方法时，这个方法需要在栈帧中分配多大的局部变量空间是完全确定的，在方法运行期间不会改变局部变量表的大小。

> 如果线程请求的栈深度大于虚拟机所允许的深度，将抛出StackOverflowError 异常，比如方法递归没有终止条件。

> 如果虚拟机栈可以动态扩展，如果扩展时无法申请到足够的内存，就会抛出OutOfMemoryError异常，比如启动了过多的线程。
## 本地方法栈（Native Method Stack）
## 堆（Heap）
## 方法区（Method Area）
## 减少内存占用的编码建议
## 参考链接
[深入理解JVM（1） : Java内存区域划分](http://www.jianshu.com/p/7ebbe102c1ae "简书")

[JVM Memory Model / Structure and Components](http://howtodoinjava.com/core-java/garbage-collection/jvm-memory-model-structure-and-components/ "HowToDoInJava")

[Java (JVM) Memory Model – Memory Management in Java](http://www.journaldev.com/2856/java-jvm-memory-model-memory-management-in-java "JournalDev")

[Java常见内存溢出异常分析](http://www.importnew.com/14604.html)