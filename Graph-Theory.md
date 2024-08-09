# 图

图，是一种比树更为复杂的数据结构，树的节点之间是一对多的关系，并且存在父与子的层级划分，而图的顶点（注意在此不叫节点）之间是**多对多的关系**，并且所有顶点都是平等的，无所谓谁是父谁是子。

表示：`G = (V, E)`，其中，G 表示一个图，v 是图 G 中顶点的有穷非空集合，E 是图 G 中边的有限集合。

## 相关概念

- 顶点（Vertex）
  - 始点（弧尾）：使用 `u` 表示；
  - 终点（弧头）：使用 `v` 表示；
- 边（Edge）
  - 无向边（边）：使用 `(u, v)` 表示；
  - 有向边（弧）：使用 `<u, v>` 表示；
- 权（Weight）
- 网（Network）
- 顶点的度（Degree）：
  - 入度（In Degree）：
  - 出度（Out Degree）：
- 路径（Path）：
  - 简单路径：
  - 回路（环）：
    - 简单回路（简单环）：

> 为什么使用 `u` 和 `v` 来表示始点和终点？

It stands to reason, within all this letters, that `U` is used because it's alphabetically close to `V`. So the edge `E` is connected to the nodes (vertices) `U` and `V`.

[查看解释链接](https://stackoverflow.com/questions/69778059/what-do-the-letters-u-and-v-representing-nodes-in-networkx-documentation-s)

## 图的分类

### 无向图（Undirected Graph）

#### 无向完全图（Undirected Complete Graph）

- 顶点集：
- 边集：

### 有向图（Directed Graph）

#### 有向完全图（Directed Complete Graph）

- 顶点集：
- 弧集：

#### 有向无环图（Directed Acyclic Graph, DAG）

- 顶点集：
- 弧集：

关于 DAG 和拓扑排序，[传送门]()