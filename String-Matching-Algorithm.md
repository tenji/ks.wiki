# 字符串匹配算法

- BF
- KMP
- RK
- BM
- Sunday

## 一、BF（Brute Force，暴力检索）

...

## 二、KMP (Knuth-Morris-Pratt)

Knuth-Morris-Pratt 字符串查找算法，简称为 “KMP 算法”，常用于在一个文本串 S 内查找一个模式串 P 的出现位置，这个算法由 Donald Knuth、Vaughan Pratt、James H. Morris 三人于 1977 年联合发表，故取这三人的姓氏命名此算法。

时间复杂度：O(n+m)

### 一、算法流程

### 二、运行过程

以从字符串 `BBC ABCDAB ABCDABCDABDE` 中查找字符串 `ABCDABD` 为例展示 KMP 算法的运行过程。

1. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp00.png)

首先，字符串"BBC ABCDAB ABCDABCDABDE"的第一个字符与搜索词"ABCDABD"的第一个字符，进行比较。因为 B 与 A 不匹配，所以搜索词后移一位。

2. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp01.png)

因为 B 与 A 不匹配，搜索词再往后移。

3. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp02.png)

就这样，直到字符串有一个字符，与搜索词的第一个字符相同为止。

4. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp03.png)

接着比较字符串和搜索词的下一个字符，还是相同。

5. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp04.png)

直到字符串有一个字符，与搜索词对应的字符不相同为止。

6. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp05.png)

这时，最自然的反应是，将搜索词整个后移一位，再从头逐个比较。这样做虽然可行，但是效率很差，因为你要把"搜索位置"移到已经比较过的位置，重比一遍。

7. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp06.png)

一个基本事实是，当空格与 D 不匹配时，你其实知道前面六个字符是"ABCDAB"。KMP 算法的想法是，设法利用这个已知信息，不要把"搜索位置"移回已经比较过的位置，继续把它向后移，这样就提高了效率。

8. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp07.png)

怎么做到这一点呢？可以针对搜索词，算出一张《部分匹配表》（Partial Match Table）。这张表是如何产生的，后面再介绍，这里只要会用就可以了。

9. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp08.png)

已知空格与 D 不匹配时，前面六个字符"ABCDAB"是匹配的。查表可知，最后一个匹配字符 B 对应的"部分匹配值"为 2，因此按照下面的公式算出向后移动的位数：

```
移动位数 = 已匹配的字符数 - 对应的部分匹配值
```

因为 6 - 2 等于4，所以将搜索词向后移动 4 位。

10. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp09.png)

因为空格与 Ｃ 不匹配，搜索词还要继续往后移。这时，已匹配的字符数为 2（"AB"），对应的"部分匹配值"为 0。所以，移动位数 = 2 - 0，结果为 2，于是将搜索词向后移 2 位。

11. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp10.png)

因为空格与 A 不匹配，继续后移一位。

12. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp11.png)

逐位比较，直到发现 C 与 D 不匹配。于是，移动位数 = 6 - 2，继续将搜索词向后移动 4 位。

13. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp12.png)

逐位比较，直到搜索词的最后一位，发现完全匹配，于是搜索完成。如果还要继续搜索（即找出全部匹配），移动位数 = 7 - 0，再将搜索词向后移动7位，这里就不再重复了。

### 三、部分匹配表

14. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp13.png)

下面介绍《部分匹配表》是如何产生的。

首先，要了解两个概念："前缀"和"后缀"。 "前缀"指除了最后一个字符以外，一个字符串的全部头部组合；"后缀"指除了第一个字符以外，一个字符串的全部尾部组合。

15. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp14.png)

"部分匹配值"就是"前缀"和"后缀"的最长的共有元素的长度。以"ABCDABD"为例，

```
　　－　"A"的前缀和后缀都为空集，共有元素的长度为0；

　　－　"AB"的前缀为[A]，后缀为[B]，共有元素的长度为0；

　　－　"ABC"的前缀为[A, AB]，后缀为[BC, C]，共有元素的长度0；

　　－　"ABCD"的前缀为[A, AB, ABC]，后缀为[BCD, CD, D]，共有元素的长度为0；

　　－　"ABCDA"的前缀为[A, AB, ABC, ABCD]，后缀为[BCDA, CDA, DA, A]，共有元素为"A"，长度为1；

　　－　"ABCDAB"的前缀为[A, AB, ABC, ABCD, ABCDA]，后缀为[BCDAB, CDAB, DAB, AB, B]，共有元素为"AB"，长度为2；

　　－　"ABCDABD"的前缀为[A, AB, ABC, ABCD, ABCDA, ABCDAB]，后缀为[BCDABD, CDABD, DABD, ABD, BD, D]，共有元素的长度为0。
```

16. 

![](https://github.com/tenji/ks/blob/master/wiki/data%20structure%20and%20algorithm/basic%20algorithm/stringmatching/kmp15.png)

"部分匹配"的实质是，有时候，字符串头部和尾部会有重复。比如，"ABCDAB"之中有两个"AB"，那么它的"部分匹配值"就是 2（"AB"的长度）。搜索词移动的时候，第一个"AB"向后移动 4 位（字符串长度-部分匹配值），就可以来到第二个"AB"的位置。

### 四、next 数组

### 五、伪代码模板

```
```

### 六、分析样例

### 七、Leecode 题目

## 三、RK（Robin-Karp，哈希检索）

## 四、BM（Boyer Moore）

## 五、Sunday

## 参考链接

- [字符串匹配的KMP算法](https://www.ruanyifeng.com/blog/2013/05/Knuth%E2%80%93Morris%E2%80%93Pratt_algorithm.html)