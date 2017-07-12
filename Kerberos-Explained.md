# Kerberos解析

*   [专业术语](#专业术语)
*   [基本概念](#基本概念)
*   [交互流程](#交互流程)
    *   [AS Exchange](#1-as-exchange)
    *   [TGS Exchange](#2-tgs-exchange)
    *   [Client/Server (CS) Exchange](#3-clientserver-cs-exchange)
    *   [Client/Server Exchange Detail](#4-clientserver-exchange-detail)
*   [登陆流程](#登陆流程)
<h2 id="专业术语">专业术语</h2>

> - Key Distribution Center (KDC)：密钥分配中心
> - Authentication Service (AS)：认证服务
> - Ticket-Granting Service (TGS)：票据授予服务，负责授予TGT
> - Ticket-Granting Ticket (TGT)：票据授予服务提供的票据，用于获取具体的ST
> - Service Ticket (ST)：服务票据
> - Principle：安全个体，被认证的个体，有一个名字和口令
> - KDC/Server Key (Long-Term Key)：长期密钥，一个只有目标服务器和KDC知道的密钥，并用来加密客户端访问这个目标服务器票据的密钥
> - Client/Server Key (Session Key)：一个短期的、单此会话的密钥，是在用户的身份和权限已经被确认后由KDC建立的用于这个用户的跟某个服务器之间的加密往来信息使用的密钥
> - KDC/User Key (Session Key)：是KDC跟用户共享的一个密钥，被用于加密这个用户跟KDC之间的消息
<h2 id="基本概念">基本概念</h2>

Kerberos是一种计算机网络授权协议，用来在非安全网路中，对个人通信以安全的手段进行身份认证。Kerberos这一名词来源于希腊神话“三个头的狗——地狱之门守护者”，Kerberos的三个头分别代表密钥分配中心、客户端用户和需要认证的服务。KDC作为Domain Controller扮演了两个功能角色：Authentication Service和Ticket-Granting Service。
## 交互流程

![](https://github.com/tenji/ks/blob/master/wiki/security%20and%20encryption/Kerberos%20Explained/kerb01.gif)
<h4 id="AS">1. AS Exchange</h4>

用户需要提供合法的用户名和密码给同域内KDC的AS部分认证以获得访问权限，认证成功之后，用户将获得一个在本域内有效的TGT。TGT的默认生命周期为10小时，并且可能在整个用户的登录会话期间更新，而不需要用户重新输入密码。TGT存储在本机的易失性存储器空间（Volatile Memory Space），用于和网络中需要访问的服务建立会话（Session）。
<h4 id="TGS">2. TGS Exchange</h4>

当需要访问某一个服务器的服务时，用户将TGT提供给KDC的TGS，TGT通过TGS的验证之后，将生成票据（Ticket）和供客户端和服务端使用的会话密钥（Session Key），这个信息就是所谓的服务票据（Service Ticket），被存储在客户端的机器。

TGS收到客户端的TGT并使用自己的密钥读取它。如果TGS通过了客户端的请求认证，则为客户端和目标服务器生成服务票证（Service Ticket）。客户端使用早先从AS回复检索的TGS会话密钥读取其部分。

    疑问：

    1、服务票据（Service Ticket）包含了票据（Ticket）和会话密钥（Session Key）吗？

    2、用户是否只能解开服务票据的会话密钥部分，而服务器可以同时解开票据和会话密钥？
<h4 id="CSE">3. Client/Server (CS) Exchange</h4>

Wait for Editing...
<h4 id="CSED">4. Client/Server Exchange Detail</h4>

<h2 id="登陆流程">登陆流程</h2>

## Kerberos主要进程
Wait for Editing...
## JAAS (JAVA Authentication and Authorization Service)
Wait for Editing...
## 在Hadoop、HBase等中的应用
Wait for Editing...
## 参考链接
[Kerberos Explained](https://msdn.microsoft.com/en-us/library/bb742516.aspx)