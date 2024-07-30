# 跳表

跳跃表（简称跳表）由美国计算机科学家 **William Pugh 发明于 1989 年**。他在论文《[Skip lists: a probabilistic alternative to balanced trees](https://15721.courses.cs.cmu.edu/spring2018/papers/08-oltpindexes1/pugh-skiplists-cacm1990.pdf)》中详细介绍了跳表的数据结构和插入删除等操作。

跳表对标的是平衡树（AVL Tree），是一种 插入/删除/搜索 都是 `O(log n)` 的数据结构。原理是在原有的有序链表上面**增加了多级索引，通过索引来实现快速查找**。它最大的优势是原理简单、容易实现、方便扩展、效率更高。因此在一些热门的项目里用来替代平衡树，如 redis, leveldb 等。

## 一、基本思想

## 二、复杂度

- 期望空间复杂度：`O(n)`
- 期望时间复杂度都：`O(logn)`

## 三、复杂度证明

...

## 四、实现跳表

### 4.1 类结构

对于每个节点 `SkipNode` 类，包含 right, down 两个指针。

```Java
class SkipNode<T>
{
    int key;
    T value;
    SkipNode right, down; // 右下个方向的指针
    public SkipNode (int key, T value) {
        this.key = key;
        this.value = value;
    }
}
```

跳表的结构和初始化也很重要，其主要参数和初始化方法为：

```Java
public class SkipList <T> {
    
    SkipNode headNode; // 头节点，入口
    int highLevel; // 当前跳表索引层数
    Random random; // 用于投掷硬币
    final int MAX_LEVEL = 32; // 最大的层

    SkipList(){
        random = new Random();
        headNode = new SkipNode(Integer.MIN_VALUE, null);
        highLevel = 0;
    }

    // 其他方法
}
```

### 4.2 查询

```Java
public SkipNode search(int key) {
    SkipNode team = headNode;
    while (team != null) {
        if(team.key == key)
        {
            return  team;
        }
        else if(team.right == null) // 右侧没有了，只能下降
        {
            team = team.down;
        }
        else if(team.right.key>key) // 需要下降去寻找
        {
            team = team.down;
        }
        else //右侧比较小向右
        {
            team = team.right;
        }
    }
    return null;
}
```

### 4.3 删除

### 4.4 插入

## 五、LeetCode 题目

## ∞、参考链接

- [跳表──没听过但很犀利的数据结构](https://lotabout.me/2018/skip-list/)
- [跳表(SkipList)设计与实现(Java)](https://www.cnblogs.com/bigsai/p/14193225.html)
- [7. Randomization: Skip Lists](https://www.youtube.com/watch?v=2g9OSRKJuzM) MIT 关于 skip list 的课程
- [Lecture Notes on Skip Lists](https://courses.csail.mit.edu/6.046/spring04/handouts/skiplists.pdf) MIT 课程讲义