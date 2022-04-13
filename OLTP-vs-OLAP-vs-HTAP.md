# OLTP vs OLAP vs HTAP

## 一、基本概念

- OLTP (OnLine Transaction Processing): 联机事务处理，OLTP 是传统的关系型数据库的主要应用，主要是基本的、日常的事务处理，例如银行交易。OLTP 主要重点是**记录当前事务的更新、插入和删除**。
- OLAP (OnLine Analytical Processing): 联机分析处理，OLAP 是数据仓库系统的主要应用，支持复杂的分析操作，侧重决策支持，并且提供直观易懂的查询结果。OLAP 主要重点是**复杂的查询**。
- HTAP (Hybrid Transaction Analytical Processing): 混合事务/分析处理，是数据库技术领域的新名词，是 OLTP 和 OLAP 合称简写，即（HTAP = OLAP + OLTP）, HTAP 既可以在线交易事务，又可以在线实时分析。

## 二、OLTP

主要特点：

## 三、OLAP

## 四、HTAP

2014年 Gartner 的一份报告中使用混合事务分析处理（HTAP）一词描述新型的应用程序框架，以打破 OLTP 和 OLAP 之间的隔阂，既可以应用于事务型数据库场景，亦可以应用于分析型数据库场景，实现实时业务决策。这种架构具有显而易见的优势：**不但避免了繁琐且昂贵的 ETL 操作，而且可以更快地对最新数据进行分析**。这种快速分析数据的能力将成为未来企业的核心竞争力之一。

### 4.1 HTAP 的合理性

- 数据刚进入数据库的时，可称之为“热数据”；热数据在 OLTP 场景下会被频繁修改。**此时数据宜行存储**。
- 随着数据慢慢变久，数据越来越“冷”；这个时候数据不太可能被频繁的修改，对数据的查询和分析越来越多。**此时数据宜列存储**。

### 4.2 TiDB

TiDB 是 PingCAP 公司基于 Google Spanner / F1 论文实现的开源分布式 NewSQL 数据库。

TiDB 的设计目标是 100% 的 OLTP 场景和 80% 的 OLAP 场景。

TiDB 对业务没有任何侵入性，能优雅的替换传统的数据库中间件、数据库分库分表等 Sharding 方案。同时它也让开发运维人员不用关注数据库 Scale 的细节问题，专注于业务开发，极大的提升研发的生产力。

#### 4.2.1 TiDB 核心特性

1. 高度兼容 MySQL

    大多数情况下，无需修改代码即可从 MySQL 轻松迁移至 TiDB，分库分表后的 MySQL 集群亦可通过 TiDB 工具进行实时迁移。

2. 水平弹性扩展

    通过简单地增加新节点即可实现 TiDB 的水平扩展，按需扩展吞吐或存储，轻松应对高并发、海量数据场景。

3. 分布式事务

    TiDB 100% 支持标准的 ACID 事务。

4. 高可用

    相比于传统主从 (M-S) 复制方案，基于 Raft 的多数派选举协议可以提供金融级的 100% 数据强一致性保证，且在不丢失大多数副本的前提下，可以实现故障的自动恢复 (auto-failover)，无需人工介入。

5. 一站式 HTAP 解决方案

    TiDB 作为典型的 OLTP 行存数据库，同时兼具强大的 OLAP 性能，配合 TiSpark，可提供一站式 HTAP 解决方案，一份存储同时处理 OLTP & OLAP，无需传统繁琐的 ETL 过程。

6. 云原生 SQL 数据库

    TiDB 是为云而设计的数据库，同 Kubernetes 深度耦合，支持公有云、私有云和混合云，使部署、配置和维护变得十分简单。

TiDB 作为典型的 OLTP 行存数据库，同时兼具强大的 OLAP 性能，配合 TiSpark，可提供一站式 HTAP 解决方案，一份存储同时处理 OLTP & OLAP，无需传统繁琐的 ETL 过程。

## 五、Amazon RDS vs Redshift

### 5.1 相似点

### 5.2 不同点

**结构**。RDS 和 Redshift 之间最重要的区别在于它们的数据处理设计。RDS 遵循 OLTP 设计，而 Redshift 遵循 OLAP 设计。

RDS 旨在为需要立即响应的实时交易提供在线服务。 Redshift 适用于可以异步执行的具有更长和更繁重数据分析的作业。

**配置和扩容**。

**数据访问**。RDS 数据库并不允许访问存储在其本地存储系统和预定义格式之外的数据。 Redshift 可以访问存储在集群本地或外部数据源中的数据。

对于外部存储的数据，Redshift 支持多种格式，例如 ORC、Parquet、JSON 和 CSV。 Redshift 经过设计和优化，可以存储和访问比 RDS 大得多的数据集。每个节点的容量最高可达 128 TB，在集群中可以存储数 PB 的数据。相比较而言，对于大多数数据库引擎，RDS 达到 100 GB 到 64 TB。

**费用**。

## 参考链接

- [When to use Amazon RDS vs. Redshift](https://www.techtarget.com/searchcloudcomputing/tip/When-to-use-Amazon-RDS-vs-Redshift)
- [RDS, Redshift, DynamoDB, and Aurora – How Do They Compare?](https://dzone.com/articles/rds-redshift-dynamodb-and-aurora-how-do-aws-manage)