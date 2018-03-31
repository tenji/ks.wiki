# Systemd
## 由来
历史上，Linux 的启动一直采用init进程。

下面的命令用来启动服务。

    $ sudo /etc/init.d/apache2 start
    # 或者
    $ service apache2 start

这种方法有两个缺点。

一是启动时间长。init进程是串行启动，只有前一个进程启动完，才会启动下一个进程。

二是启动脚本复杂。init进程只是执行启动脚本，不管其他事情。脚本需要自己处理各种情况，这往往使得脚本变得很长。
## 概述

## 系统管理
## PrivateTmp属性

## 参考链接
- [Systemd 入门教程：命令篇](http://www.ruanyifeng.com/blog/2016/03/systemd-tutorial-commands.html)
- [Systemd Unit文件中PrivateTmp字段详解-Jason.Zhi](https://www.cnblogs.com/lihuobao/p/5624071.html)
- [systemd PrivateTmp=true就是个坑  ](http://guzhongbin1989.blog.163.com/blog/static/189066764201681114959825/?ignoreua)
- [document that PrivateTmp does not work for user instances](https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/1612340)