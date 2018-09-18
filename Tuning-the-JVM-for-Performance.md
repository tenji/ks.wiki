# JVM 调优设置
## 一、堆大小设置
典型设置：
### 1.1 -Xmx3550m -Xms3550m -Xmn2g -Xss128k

`-Xmx3550m`：设置JVM最大可用内存为3550M

`-Xms3550m`：设置JVM促使内存为3550m。此值可以设置与-Xmx相同，以避免每次垃圾回收完成后JVM重新分配内存
- -Xmx3550m -Xms3550m -Xss128k -XX:NewRatio=4 -XX:SurvivorRatio=4 -XX:MaxPermSize=16m -XX:MaxTenuringThreshold=0
## 二、回收器选择
## 三、辅助信息
## 四、常见配置汇总
## 五、调优总结
## 参考链接
- [JVM调优总结 -Xms -Xmx -Xmn -Xss](https://www.cnblogs.com/likehua/p/3369823.html)