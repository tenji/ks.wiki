# HBase Shell常用命令
## 表管理
- 查看有哪些表  
`$ hbase(main)> list`
- 查询表行数（比较耗时）  
`# 语法：count <table>, { INTERVAL => <INTERVAL> }；其中，INTERVAL为统计的行数间隔，默认为1000`  
`$ hbase(main)> count 'stream', { INTERVAL => 10000 }`
- 创建表  
`# 语法：create <table>, {NAME => <family>, VERSIONS => <VERSIONS>}`  
`# 例如：创建表t1，有两个family name：f1，f2，且版本数均为2`  
`$ hbase(main)> create 't1',{NAME => 'f1', VERSIONS => 2},{NAME => 'f2', VERSIONS => 2}`
- 删除表  
`# 分两步：首先disable，然后drop`  
`$ hbase(main)> disable 't1'`  
`$ hbase(main)> drop 't1'`
## 表数据管理
### 添加数据
`$ hbase(main)> put 'stream','rowkey001','f1:col1','value01'`
### 查询数据
#### 1. 查询某行数据
#### 2. 扫描表
以stream表为例，stream表的表结构如下：


##### 1). STARTROW
##### 2). TIMERANGE
##### 3). FILTER
  - ValueFilter

谁的值=sku188

`$ hbase(main)> scan 'test1', {FILTER=>"ValueFilter(=,'binary:sku188')"}`

谁的值包含88

`$ hbase(main)> scan 'test1', {FILTER=>"ValueFilter(=,'substring:88')"}`

  - ColumnPrefixFilter

  - PrefixFilter

RowKey中以6352bba7aaab443aa1d9943efc586a68为前缀的数据

`$ hbase(main)> scan 'stream', {FILTER => "PrefixFilter('6352bba7aaab443aa1d9943efc586a68')"}`
  - FirstKeyOnlyFilter
  - PageFilter

`$ hbase(main)> scan 'stream',{FILTER => "PageFilter(10)"}`
  - RowFilter

使用`RowFilter`必须先`import`相关的包：

    import org.apache.hadoop.hbase.filter.RegexStringComparator
    import org.apache.hadoop.hbase.filter.CompareFilter
    import org.apache.hadoop.hbase.filter.SubstringComparator
    import org.apache.hadoop.hbase.filter.RowFilter

查询`RowKey`满足正则表达式`".*\\.[2]\\..*"`的记录（`RegexStringComparator`）

    $ hbase(main)> import org.apache.hadoop.hbase.filter.RegexStringComparator
    $ hbase(main)> import org.apache.hadoop.hbase.filter.CompareFilter
    $ hbase(main)> import org.apache.hadoop.hbase.filter.SubstringComparator
    $ hbase(main)> import org.apache.hadoop.hbase.filter.RowFilter
    $ hbase(main)> scan 'stream', {FILTER => RowFilter.new(CompareFilter::CompareOp.valueOf('EQUAL'), RegexStringComparator.new('.*\\.[2]\\..*'))}

查询`RowKey`中包含字符串`.2.`的记录（`SubstringComparator`）

    $ hbase(main)> import org.apache.hadoop.hbase.filter.CompareFilter
    $ hbase(main)> import org.apache.hadoop.hbase.filter.SubstringComparator
    $ hbase(main)> import org.apache.hadoop.hbase.filter.RowFilter
    $ hbase(main)> scan 'stream', {FILTER => RowFilter.new(CompareFilter::CompareOp.valueOf('EQUAL'), SubstringComparator.new('.2.'))}
#### 3. 查询表中的数据行数
### 删除数据
- 删除行中某列  
`# 语法：delete <table>, <rowkey>,  <family:column>, <timestamp>，必须指定列名`  
`$ hbase(main)> delete 'stream','rowkey001','f1:col1'`
- 删除行  
`# 语法：deleteall <table>, <rowkey>,  <family:column>, <timestamp>，可以不指定列名，删除整行数据`  
`$ hbase(main)> deleteall 'stream','rowkey001'`
- 删除表中所有数据  
`# 具体过程：disable table -> drop table -> create table`  
`$ hbase(main)> truncate 'stream'`
### 修改数据
- 修改行中某列  
`# 语法：put 'table name', 'row', 'column family:column name', 'new value'`  
`$ hbase(main)> put 'stream', 'rowkey001', 'f1:col1', 'newValue'`
## 权限管理
## 配置管理
## 参考链接
- [HBase Shell Commands in Practice](http://hadooptutorial.info/hbase-shell-commands-in-practice/)