# 关于 HashMap

在 Java 中，HashMap 从 Java 1.2 开始就是 Java 集合的一部分。该类位于 `java.uti`l 包中。它提供了 Java Map 接口的基本实现。 Java 中的 HashMap 将数据存储在（键，值）对中，你可以通过其他类型（例如整数）的索引来访问它们。

## Java 中 HashMap 的继承关系

继承关系图待添加...

## 底层数据结构

- 1.8 以前：数组 + 单链表

![](https://raw.githubusercontent.com/tenji/ks/master/wiki/java/javase/collection/hashmap/hashmap.webp)

```Java
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;

    Node(int hash, K key, V value, Node<K,V> next) {
        this.hash = hash;
        this.key = key;
        this.value = value;
        this.next = next;
    }

    ...
}
```

- 1.8 以后：数组 + 单链表 + 红黑树（链表长度超过 8 就转化为红黑树，低于 6 就会退回链表）

![](https://github.com/tenji/ks/blob/master/wiki/java/javase/collection/hashmap/hashmap-1.webp)

```Java
/**
 * Entry for Tree bins. Extends LinkedHashMap.Entry (which in turn
 * extends Node) so can be used as extension of either regular or
 * linked node.
 */
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
    TreeNode<K,V> parent;  // red-black tree links
    TreeNode<K,V> left;
    TreeNode<K,V> right;
    TreeNode<K,V> prev;    // needed to unlink next upon deletion
    boolean red;
    TreeNode(int hash, K key, V val, Node<K,V> next) {
        super(hash, key, val, next);
    }

    /**
     * Returns root of tree containing this node.
     */
    final TreeNode<K,V> root() {
        for (TreeNode<K,V> r = this, p;;) {
            if ((p = r.parent) == null)
                return r;
            r = p;
        }
    }

    ...
}
```

> 为什么转变条件 `8` 和 `6` 会有一个差值？

如果没有差值，都是 `8`，那么如果频繁的插入删除元素，链表个数又刚好在 `8` 徘徊，那么就会频繁的发生链表转树，树转链表。

## 复杂度

- 时间复杂度
  - 插入：`O(1)`
  - 删除：`O(1)`
  - 搜索：`O(1)`
- 空间复杂度：`O(n)`

## 源码及关键函数解析

### Java7

#### `hash`（扰动函数）

```Java
static int hash(int h) {
    // This function ensures that hashCodes that differ only by
    // constant multiples at each bit position have a bounded
    // number of collisions (approximately 8 at default load factor).

    h ^= (h >>> 20) ^ (h >>> 12);
    return h ^ (h >>> 7) ^ (h >>> 4);
}
```

#### `get`

#### `put`

#### `remove`

### Java8

#### `hash`（扰动函数）

```Java
static final int hash(Object key) {
    int h;
    // key.hashCode()：返回散列值也就是 hashcode
    // ^：按位异或
    // >>>：无符号右移，忽略符号位，空位都以 0 补齐
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

方法流程：

1. 计算 key 的哈希值：`h = key.hashCode()`；
2. 哈希值（int 类型，长度为 `32` 位）和右移 `16` 位（前 16 位补零）的哈希值做异或运算，得到最终的哈希值并返回。（相当于混合了原哈希值中的高位和低位，增大了随机性）

计算过程图待添加...

> 怎么根据哈希值计算数组坐标？

#### `get`

方法流程：

1. 

#### `put`

#### `remove`

#### `resize`（扩容）

## ∞、参考链接

- [HashMap in Java](https://www.geeksforgeeks.org/java-util-hashmap-in-java-with-examples/)