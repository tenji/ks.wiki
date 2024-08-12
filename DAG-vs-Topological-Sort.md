# 有向无环图 & 拓扑排序

## 一、有向无环图

在图论中，如果一个有向图从任意顶点出发无法经过若干条边回到该点，则这个图是一个**有向无环图**（英语：Directed Acyclic Graph，缩写：**DAG**）。

> 有向无环图和树是什么关系？

因为有向无环图中从一个点到另一个点有可能存在两种路线，因此有向无环图未必能转化成树，但任何有向树均为有向无环图。

更多关于图的内容，[传送门](https://github.com/tenji/ks/wiki/Graph-Theory)

## 二、拓扑排序

### 2.1 Kahn 算法

> Kahn 是广度优先搜索（BFS）吗？

Kahn's algorithm is almost a BFS.

#### 过程

1. 识别没有入度的顶点；
2. 将该顶点添加到队列；
3. 将该顶点从图中删除，对应的就是出队列以及依赖该顶点的顶点入度减一；
4. 重复以上流程。

以上循环会在不再有入度为零的顶点时结束。发生这种情况的原因有两个：

1. 没有剩余顶点。我们已将它们全部从图中取出，并将它们添加到拓扑排序中；
2. 还剩下一些顶点，但它们都有传入边（Incoming Edge）。这意味着该图有环，并且不存在拓扑排序。

#### 伪代码

```
L ← Empty list that will contain the sorted elements
S ← Set of all nodes with no incoming edges
while S is not empty do
    // 入度为零的顶点出队
    remove a node n from S
    insert n into L
    for each node m with an edge e from n to m do
        // 将该顶点从图中删除，对应的就是出队列以及依赖该顶点的顶点入度减一
        remove edge e from the graph
        // 没有入度的顶点加入队列
        if m has no other incoming edges then
            insert m into S
if graph has edges then
    return error (graph has at least one cycle)
else
    return L (a topologically sorted order)
```

#### 复杂度

假设 `E` 表示边的数量；`V` 表示节点的数量。

- 时间复杂度：`O(E + V)`
- 空间复杂度：`O(V)`

#### 代码实现

使用邻接表存储图，关于邻接表，[传送门](https://github.com/tenji/ks/wiki/Graph-Theory#32-%E9%82%BB%E6%8E%A5%E8%A1%A8adjacency-list)

```Java

```

### 2.2 DFS 算法

#### 过程

1. 

#### 伪代码

```
L ← Empty list that will contain the sorted nodes
while exists nodes without a permanent mark do
    select an unmarked node n
    visit(n)

function visit(node n)
    if n has a permanent mark then
        return
    if n has a temporary mark then
        stop   (graph has at least one cycle)

    mark n with a temporary mark

    for each node m with an edge from n to m do
        visit(m)

    mark n with a permanent mark
    add n to head of L
```

#### 复杂度

假设 `E` 表示边的数量；`V` 表示节点的数量。

- 时间复杂度：`O(E + V)`
- 空间复杂度：`O(V)`

#### 代码实现

```Java
```

### 拓扑排序的结果顺序唯一吗？

一般情况下，拓扑排序并非唯一。有向无环图仅仅在存在一条路径可以包含其所有顶点的情况下，有唯一的拓扑排序方式，这时，拓扑排序与它们在这条路径中出现的顺序相同。

### 三、Leetcode 题目

- [207. 课程表](https://leetcode.cn/problems/course-schedule/)
- [210. 课程表 II](https://leetcode.cn/problems/course-schedule-ii/)

## ∞、参考链接

- [Directed acyclic graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph) 维基百科
- [拓扑排序](https://oi-wiki.org/graph/topo/) OI Wiki
- [Topological Sort](https://www.interviewcake.com/concept/java/topological-sort)
- [Topological Sorting](https://www.geeksforgeeks.org/topological-sorting/)