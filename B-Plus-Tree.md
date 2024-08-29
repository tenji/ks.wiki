# B+ 树

B+ 树是 B 树数据结构的一种变体。在 B+ 树中，数据指针仅存储在树的叶节点处。在 B+ 树中，叶节点的结构与内部节点的结构不同。叶节点对于搜索字段（Key）的每个值都有一个条目，以及指向记录（或包含该记录的块）的数据指针。B+ 树的叶节点链接在一起，以提供对记录的搜索字段的有序访问。B+ 树的内部节点用于指导搜索。叶节点中的一些搜索字段值在 B+ 树的内部节点中重复。

## 一、历史

没有一篇论文单独介绍 B+ 树的概念。相反，在叶节点中维护所有数据的概念被反复提出，作为 B 树的一个有趣变体，由 R. Bayer 和 E. McCreight 引入。Douglas Comer 在对 B 树（也包括 B+ 树）的早期调查中指出，B+ 树用于 IBM 的 VSAM 数据访问软件，并引用了 1973 年 IBM 发表的一篇文章。

## B+ 树的特性

可以参考 B 树的特性：[传送门](https://github.com/tenji/ks/wiki/B%E2%80%90Tree#%E4%BA%8Cb-%E6%A0%91%E7%9A%84%E7%89%B9%E6%80%A7)

#### B+ 树可视化操作

[B+ Tree Visualization](https://www.cs.usfca.edu/~galles/visualization/BPlusTree.html)

可视化操作图待补充...

## B+ 树的结构

B+ 树包含两种类型的节点：

- **内部节点**（Internal Nodes）：
- **叶子节点**（Leaf Nodes）：叶节点是具有 n 个指针的节点。

B+ 树示例图待补充...

## Java 实现

### B+ Tree Class

### B+ Tree Node Structure

```Java
// B+ Tree Node class to represent
// internal and leaf nodes
class BPlusTreeNode {
    // True for leaf nodes, False for internal nodes
    boolean isLeaf; 

    // The keys stored in this node
    List<Integer> keys; 

    // Children nodes (for internal nodes)
    List<BPlusTreeNode> children; 

    // Link to the next leaf node
    BPlusTreeNode next; 

    // Constructor to initialize a node
    public BPlusTreeNode(boolean isLeaf) {
        this.isLeaf = isLeaf;
        this.keys = new ArrayList<>();
        this.children = new ArrayList<>();
        this.next = null;
    }
}
```

完整的 Demo 实现，[传送门]()

## B+ 树的应用

## B+ 树 vs B 树

- B+ 树的**层级更少**：相较于 B 树，B+ 每个非叶子节点存储的关键字数更多，树的层级更少所以查询数据更快；
- B+ 树的**查询速度更稳定**：B+ 所有关键字数据地址都存在叶子节点上，所以每次查找的次数都相同所以查询速度要比 B 树更稳定；
- B+ 树天然**具备排序功能**：：B+ 树所有的叶子节点数据构成了一个有序链表，在查询大小区间的数据时候更方便，数据紧密性很高，缓存的命中率也会比 B 树高；
- B+ 树**全节点遍历更快**：B+ 树遍历整棵树只需要遍历所有的叶子节点即可，而不需要像 B 树一样需要对每一层进行遍历，这有利于数据库做全表扫描。

| **Aspect**         | **B-Tree**                                                           | **B+ Tree**                                                         |
|---------------------|-----------------------------------------------------------------------|---------------------------------------------------------------------|
| **Structure**       | Separate leaf nodes for data storage and internal nodes for indexing  | Nodes store both keys and data values                               |
| **Leaf Nodes**      | Leaf nodes form a linked list for efficient range-based queries       | Leaf nodes do not form a linked list                                |
| **Order**           | Higher order (more keys)                                              | Lower order (fewer keys)                                            |
| **Key Duplication** | Typically allows key duplication in leaf nodes                        | Usually does not allow key duplication                              |
| **Disk Access**     | Better disk access due to sequential reads in a linked list structure | More disk I/O due to non-sequential reads in internal nodes         |
| **Applications**    | Database systems, file systems, where range queries are common        | In-memory data structures, databases, general-purpose use           |
| **Performance**     | Better performance for range queries and bulk data retrieval          | Balanced performance for search, insert, and delete operations      |
| **Memory Usage**    | Requires more memory for internal nodes                               | Requires less memory as keys and values are stored in the same node |

## ∞、参考链接

- [B+ tree](https://en.wikipedia.org/wiki/B%2B_tree#:~:text=A%20B%2B%20tree%20can%20be,context%20%E2%80%94%20in%20particular%2C%20filesystems.) Wikipedia
- [Introduction of B+ Tree](https://www.geeksforgeeks.org/introduction-of-b-tree/)
- [Java Program to Implement B+ Tree](https://www.geeksforgeeks.org/java-program-to-implement-b-tree/)
- [Difference between B tree and B+ tree](https://www.geeksforgeeks.org/difference-between-b-tree-and-b-tree/)