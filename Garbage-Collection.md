# 垃圾回收器与内存分配策略
![](https://github.com/tenji/ks/blob/master/wiki/jvm/jvm%20memory%20model/garbage-collector.jpeg)
## 对象已死？

## 垃圾收集算法
#### 1. 标记-清除算法（Mark-Sweep）
#### 2. 复制算法（Copying）
#### 3. 标记-整理算法（Mark-Compact）
#### 4. 分代收集算法（Generational Collection）
## 垃圾收集器
![](https://github.com/tenji/ks/blob/master/wiki/jvm/jvm%20memory%20model/Types-of-Java-Garbage-Collectors.jpg)
#### 1. Serial 收集器
Serial收集器是最基本、历史最悠久的收集器，曾经（在JDK 1.3.1之前）是虚拟机新生代收集的唯一选择。
#### 2. ParNew 收集器
#### 3. Parallel Scavenge 收集器
#### 4. Serial Old 收集器
#### 5. Parallel Old 收集器
#### 6. CMS 收集器
#### 7. G1 收集器
## 内存分配与回收策略

## 参考链接
[JVM中的G1垃圾回收器](http://www.ranling.com/category/it/483925.html)

[Minor GC vs Major GC vs Full GC](https://dzone.com/articles/minor-gc-vs-major-gc-vs-full)

[Types of Java Garbage Collectors](http://javapapers.com/java/types-of-java-garbage-collectors/)