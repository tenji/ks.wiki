# HBase架构
## HBase 架构组件
物理上看, HBase 系统有3种类型的后台服务程序, 分别是 `Region Server`, `Master Server` 和 `ZooKeeper`。`Region Server` 负责实际数据的读写. 当访问数据时, 客户端与 HBase 的 `Region Server` 直接通信。`Master Server` 管理 Region 的位置, DDL（新增和删除表结构）。`ZooKeeper` 负责维护和记录整个 HBase 集群的状态。

所有的 HBase 数据都存储在 HDFS 中. 每个 `Region Server` 都把自己的数据存储在 HDFS 中。如果一个服务器既是 `Region Server` 又是 HDFS 的 Datanode。那么这个 `Region Server` 的数据会在把其中一个副本存储在本地的 HDFS 中，加速访问速度。

但是, 如果是一个新迁移来的 `Region Server`，这个 `Region Server` 的数据并没有本地副本。直到 HBase 运行 compaction，才会把一个副本迁移到本地的 Datanode 上面。

HDFS 的 NameNode 存储着组成文件的所有数据块（Data Blocks）的元数据信息。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig1.png"/>
</div>

## Regions
HBase 的表根据 Row Key 的区域分成多个 Region，一个 Region 包含这这个区域内所有数据。而 `Region Server` 负责管理多个 Region，负责在这个 `Region Server` 上的所有 Region 的读写操作. 一个 `Region Server` 最多可以管理1000个 Region。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig2.png"/>
</div>

    1. RegionServer 就是 HBase 的各个节点，针对的是机器而言。
    2. Region 是 HBase 数据存储和管理的基本单位，一个表中可以包含一个或多个 Region，Region 针对 HBase 中的数据表。
    3. 每个 Region 只能被一个 RegionServer 提供服务，RS 可以同时服务多个 Region，来自不同 RS上 的 Region 组合成表格的整体逻辑视图。
    4. Region Server 和 Region 只是逻辑上的关系，某个节点的 Region Server 并不仅仅管理本节点上的 Region。

## HBase HMaster
`HBase Maste` 主要负责分配 Region 和操作 DDL（如新建和删除表）等。

HBase Master的主要功能：

- 协调 `RegionServer`
  - 集群启动时分配 Region，数据恢复或者动态调整负载（Load Balance）时，重新分配 Region
  - 监控集群中所有 `RegionServer` 的状态（监听 `ZooKeeper` 的通知）
- 管理功能
  - 提供 DDL 相关的 API，新建（create），删除（delete）和更新（update）表结构。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig3.png"/>
</div>

## ZooKeeper: The Coordinator
HBase 使用 `ZooKeeper` 作为分布式协调服务来维护集群中的服务器状态。`Zookeeper` 维护哪些服务器处于活跃和可用状态，并提供服务器故障通知。`ZooKeeper` 使用一致性（consensus）来保证共同的共享状态。需要注意的是，需要3台以上的服务器节点来保证 `ZooKeeper` 的一致性。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig4.png"/>
</div>

## How the Components Work Together
`Zookeeper` 用于协调分布式系统成员的共享状态信息。`Region Servers` 和主 `HMaster` 通过会话连接到 `ZooKeeper`。`ZooKeeper` 通过心跳维护活动会话的临时节点。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig5.png"/>
</div>

每个 `Region Server` 创建一个临时节点。`HMaster` 监视这些节点以便发现可用的 `Region Servers`，并监视这些节点以防服务器故障。为了高可用需求, `HMaster` 也有多个, 这些节点也同时向 `Zookeeper` 注册临时节点。`Zookeeper` 把第一个成功注册的 HMaster 节点设置成 active
 状态，而其他 HMaster 节点处于 inactive 状态。

如果 `Zookeeper` 在规定时间内没有收到 active 的 HMaster 节点的心跳，连接会话超时，对应的临时节也自动删除。之前处于 inactive 的
 HMaster 节点得到通知，马上变成 active 状态，立即提供服务。

同样，如果 `Zookeeper` 没有及时收到 `Region Server` 的心跳，会话过期，临时节点删除。`HMaster` 得知 `Region Server` 宕机，启动数据恢复方案。

## HBase First Read or Write
HBase 把各个 Region 的位置信息存储在一个特殊的表中，这个表叫做 META 表。`Zookeeper` 里面存储了这个 Meta 表的位置信息。

这是客户端第一次读取或写入 HBase 时的过程：
1. 客户端访问 `Zookeepr`, 得到了具体 META 表的位置；
2. 客户端再访问真正的 META 表, 从 META 表里面得到 Row Key 所在的 `Region Server`，同时缓存 META 表的位置和 Row Key 的位置信息；
3. 访问 Row Key 所在的 Region Server，得到需要的真正数据。

再次读取时，客户端将使用缓存来检索 META 表的位置和以前读取过的 Row Key。这样的话，客户端就不需要重复查询 META 表，除非 Region Server 由于宕机等原因迁移到其他节点导致客户端访问失败，客户端才会重新查询并更新缓存。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig6.png"/>
</div>

    我们访问 HBase 的时候，先去 META 表查找定位这条记录属于哪个 Region，然后定位到这个 Region 属于哪个 Region Server，然后就到哪个 Region Server 里面查找对应 Region 中的数据。

## HBase Meta Table
- META 表存储着所有 Region 的列表；
- META 表用类似于 Btree 的方式存储；
- META 表的结构如下:
  - Key: region start key, region id
  - Values: RegionServer

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig7.png"/>
</div>

## Region Server Components
`Region Server` 运行在 HDFS 的 DataNode 上面，它有下面4个部分组成：
- WAL：写入日志（Write Ahead Log）是分布式文件系统上的一个文件。WAL 用于存储尚未被持久化到磁盘的新数据；它用于故障情况下的数据恢复。
- BlockCache：是读取缓存。它将经常读取的数据存储在内存中，最近最少使用（LRU）的数据在缓存容量满时被清楚。
- MemStore：是写入缓存。用来存储尚未写入磁盘的新数据。每个 Region 的每个列簇（Column Family）都有一个 MemStore。MemStore 的数据在写入硬盘前，会先根据 Key 排序，然后写入硬盘。
- HFiles: HDFS 上的数据文件, 里面存储着排序后的 KeyValue 对。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig8.png"/>
</div>

## HBase Write Steps (1)
- 当 HBase 客户端发起 Put 请求, 第一步是将数据写入预写日志（WAL）；
- WAL 用于在服务器崩溃的情况下恢复尚未保存的数据。

<div align="center">
<img src="https://github.com/tenji/ks/blob/master/wiki/database/nosql/hbase/HBaseArchitecture-Blog-Fig9.png"/>
</div>

## HBase Write Steps (2)
## HBase MemStore
## HBase Region Flush
## HBase HFile
## HBase HFile Structure
## HFile Index
## HBase Read Merge
## HBase Read Merge
## HBase Minor Compaction
## HBase Major Compaction
## Region = Contiguous Keys
## Region Split
## Read Load Balancing
## HDFS Data Replication
## HDFS Data Replication (2)
## HBase Crash Recovery
## Data Recovery
## Apache HBase Architecture Benefits
## Apache HBase Has Problems Too…
## MapR-DB with MapR-FS does not have these problems
## Key differences between MapR-DB and Apache HBase
## 参考链接
- [An In-Depth Look at the HBase Architecture](https://mapr.com/blog/in-depth-look-hbase-architecture/)
- [深度分析HBase架构](https://zhuanlan.zhihu.com/p/30414252)