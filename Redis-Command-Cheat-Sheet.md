# Redis Cli 常用命令
*   [Key](#Key)
    *   [Keys](#Keys)
    *   [type](#type)
    *   [del](#del)
*   [String](#String)
    *   [get](#get)
*   [Hash](#Hash)
    *   [HSET](#HSET)
    *   [HDEL](#HDEL)
    *   [HGET](#HGET)
    *   [HGETALL](#HGETALL)
*   [List](#List)
    *   [LLEN](#LLEN)
    *   [LINDEX](#LINDEX)
    *   [LRANGE](#LRANGE)
*   [Set](#Set)

<h2 id="Key">Key（键）</h2>

<h4 id="Keys">Keys pattern</h4>

匹配数据库中所有 key

```shell
redis> KEYS *
```

匹配 hello ， hallo 和 hxllo 等

```shell
redis> KEYS h?llo
```

匹配 hllo 和 heeeeello 等

```shell
redis> KEYS h*llo
```

匹配 hello 和 hallo ，但不匹配 hillo

```shell
redis> KEYS h[ae]llo
```

KEYS 的速度非常快，但在一个大的数据库中使用它仍然可能造成性能问题，如果你需要从一个数据集中查找特定的 key ，你最好还是用 Redis 的集合结构(set)来代替。

<h4 id="type">type pattern</h4>

返回 key 所储存的值的类型。

```shell
redis> TYPE weather
```

返回值：
- none (key不存在)
- string (字符串)
- list (列表)
- set (集合)
- zset (有序集)
- hash (哈希表)

Here are the commands to retrieve key value:

    if value is of type string -> GET <key>
    if value is of type hash -> HGETALL <key>
    if value is of type lists -> lrange <key> <start> <end>
    if value is of type sets -> smembers <key>
    if value is of type sorted sets -> ZRANGEBYSCORE <key> <min> <max>

<h4 id="del">DEL key [key ...]</h4>

删除给定的一个或多个 key 。不存在的 key 会被忽略。

```shell
redis> DEL weather
```

<h2 id="String">String（字符串）</h2>

<h4 id="get">GET Key</h4>

返回 key 所关联的字符串值。如果 key 不存在那么返回特殊值 nil。假如 key 储存的值不是字符串类型，返回一个错误，因为 GET 只能用于处理字符串值。

```shell
redis> GET db
```

<h2 id="Hash">Hash（哈希表）</h2>

<h4 id="HSET">HSET key field value</h4>

将哈希表 key 中的域 field 的值设为 value

```shell
redis> HSET website google "www.g.cn"
```

<h4 id="HDEL">HDEL key field [field ...]</h4>

删除哈希表 key 中的一个或多个指定域，不存在的域将被忽略

```shell
redis> HDEL abbr a
```

<h4 id="HGET">HGET key field</h4>

返回哈希表 key 中给定域 field 的值

```shell
redis> HGET site redis
```

<h4 id="HGETALL">HGETALL key</h4>

返回哈希表 key 中，所有的域和值

```shell
redis> hgetall partition.e3a064c529984841891c49b68d413255.dis-dsp.0
```

<h2 id="List">List（列表）</h2>

<h4 id="LLEN">LLEN key</h4>

获取列表长度

```shell
redis> LLEN key
```

<h4 id="LINDEX">LINDEX key index</h4>

通过索引获取列表中的元素

```shell
redis> LINDEX key index
```

<h4 id="LRANGE">LRANGE key start stop</h4>

获取列表指定范围内的元素

```shell
redis> LRANGE key start stop
```

<h2 id="Set">Set（集合）</h2>

<h2 id="SortedSet">SortedSet（有序集合）</h2>

<h2 id="Pub/Sub">Pub/Sub（发布/订阅）</h2>

<h2 id="Transaction">Transaction（事务）</h2>

<h2 id="Script">Script（脚本）</h2>

<h2 id="Connection">Connection（连接）</h2>

<h2 id="Server">Server（服务器）</h2>

<h2 id="参考链接">参考链接</h2>

[Redis 命令参考](http://redisdoc.com/)