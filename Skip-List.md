# 跳表

跳跃表（简称跳表）由美国计算机科学家 **William Pugh 发明于 1989 年**。他在论文《[Skip lists: a probabilistic alternative to balanced trees](https://15721.courses.cs.cmu.edu/spring2018/papers/08-oltpindexes1/pugh-skiplists-cacm1990.pdf)》中详细介绍了跳表的数据结构和插入删除等操作。

跳表对标的是平衡树（AVL Tree）和二分查找，是一种 插入/删除/搜索 复杂度都是 `O(log n)` 的数据结构。原理是在原有的有序链表上面**增加了多级索引，通过索引来实现快速查找**。它最大的优势是原理简单、容易实现、方便扩展、效率更高。因此在一些热门的项目里用来替代平衡树，如 redis, leveldb 等。

## 一、基本概念

- `Level`（级别）：SkipList 由多个级别组成。底层（0 级）是包含所有元素的常规链表。每个较高级别都充当“快速通道”，包含较少的元素并跳过较低级别中的多个元素。
- `Probability and height`（概率和高度）：元素出现的级别数由概率决定，每个位于第 i 层的节点有 p 的概率出现在第 i + 1 层，p 为常数。
- `Head Pointers`（头指针）：每个级别都有一个头指针，指向该级别的第一个元素，以便于快速访问每个级别的元素。

> Probability（概率）一般建议取值是多少？

正常来讲，Probability 取值越小，跳表的级别/层数越低。Probability 一般取值是 `1/2`，但是这个不是强制的，比如 Redis 中的跳表 `p = 1/4`

一个元素级别/层数可以使用以下部分代码生成：

```Java
// 理论来讲，一级索引中元素个数应该占原始数据的 50%，二级索引中元素个数占 25%，三级索引12.5% ，一直到最顶层。
// 因为这里每一层的晋升概率是 50%。对于每一个新插入的节点，都需要调用 randomLevel 生成一个合理的层数。
// 该 randomLevel 方法会随机生成 1~MAX_LEVEL 之间的数，且 ：
//        50%的概率返回 1
//        25%的概率返回 2
//      12.5%的概率返回 3 ...
private int randomLevel() {
    int level = 1;

    while (Math.random() < SKIPLIST_P && level < MAX_LEVEL)
      level += 1;
    return level;
}
```

## 二、基本思想

## 三、复杂度

- 期望空间复杂度：`O(n)`
- 期望时间复杂度都：`O(logn)`

## 四、复杂度证明

...

## 五、Java 实现

### 5.1 跳表类

```Java
public class SkipList {

  private Node head = new Node();  // 带头链表
  private static final float SKIPLIST_P = 0.5f;
  private static final int MAX_LEVEL = 16;
  private int levelCount = 1;

  ...
}
```

### 5.2 节点结构

```Java
class Node {
  private int data = -1;
  private Node forwards[] = new Node[MAX_LEVEL];
  private int maxLevel = 0;

  @Override
  public String toString() {
    StringBuilder builder = new StringBuilder();
    builder.append("{ data: ");
    builder.append(data);
    builder.append("; levels: ");
    builder.append(maxLevel);
    builder.append(" }");

    return builder.toString();
  }
}
```

### 5.3 搜索

```Java

```

### 5.4 删除

### 5.5 插入

完整的 Demo 实现，[传送门](https://github.com/tenji/My-Leetcode-Java/blob/main/src/main/java/linkedlist/skiplist/SkipList.java)

## 六、LeetCode 题目

## ∞、参考链接

- [跳表──没听过但很犀利的数据结构](https://lotabout.me/2018/skip-list/)
- [Skip List--跳表（全网最详细的跳表文章没有之一）](https://www.jianshu.com/p/9d8296562806)
- [跳表(SkipList)设计与实现(Java)](https://www.cnblogs.com/bigsai/p/14193225.html)
- [7. Randomization: Skip Lists](https://www.youtube.com/watch?v=2g9OSRKJuzM) MIT 关于 skip list 的课程
- [Lecture Notes on Skip Lists](https://courses.csail.mit.edu/6.046/spring04/handouts/skiplists.pdf) MIT 课程讲义