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

> - Key Distribution Center(KDC)：密钥分配中心
> - Authentication Service(AS)：认证服务
> - Ticket-Granting Service(TGS)：票据授予服务，负责授予TGT
> - Ticket-Granting Ticket(TGT)：票据授予服务提供的票据，用于获取具体的ST
> - Service Ticket(ST)：服务票据
> - Principle：安全个体，被认证的个体，有一个名字和口令
<h2 id="基本概念">基本概念</h2>

Kerberos是一种计算机网络授权协议，用来在非安全网路中，对个人通信以安全的手段进行身份认证。Kerberos这一名词来源于希腊神话“三个头的狗——地狱之门守护者”，Kerberos的三个头分别代表密钥分配中心、客户端用户和需要认证的服务。KDC作为Domain Controller扮演了两个功能角色：Authentication Service和Ticket-Granting Service。
## 交互流程
<h4 id="AS">1. AS Exchange</h4>
  
Wait for Editing...
<h4 id="TGS">2. TGS Exchange</h4>

Wait for Editing...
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