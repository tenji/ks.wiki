# 数字证书和数字签名
## Terminologies
> - CA (Certificate Authority)：证书授证中心，即数字证书的申请及签发机关。
> - KPI (Public Key Infrastructure)：公钥基础设施，可以理解为利用公钥技术为网络应用提供加密和数字签名等密码服务以及必需的密钥和证书管理体系。
## X.509标准
## 证书结构
## 证书格式
数字证书体现为一个或一系列相关经过加密的数据文件。常见格式有：
- 符合 PKI ITU-T X509 标准，传统标准（.DER .PEM .CER .CRT）
- 符合 PKCS#7 加密消息语法标准(.P7B .P7C .SPC .P7R)
- 符合 PKCS#10 证书请求标准(.p10)
- 符合 PKCS#12 个人信息交换标准（.pfx *.p12）

当然，这只是常用的几种标准，其中，X509证书还分两种编码形式：
- X.509 DER (Distinguished Encoding Rules)编码，后缀为：.DER .CER .CRT
- X.509 BASE64 编码，后缀为：.PEM .CER .CRT
## 数字签名
## 证书示例
## 应用场景
#### 使用数字证书登录业务系统
#### 使用证书登录设备
#### 识别钓鱼网站
#### 朔源
## 参考链接
[数字签名是什么？](http://www.ruanyifeng.com/blog/2011/08/what_is_a_digital_signature.html "阮一峰的网络日志")

[数字证书及CA的扫盲介绍](http://kb.cnblogs.com/page/194742/)

[PKI系统与数字证书结构](http://www.enkichen.com/2016/04/12/certification-and-pki/)