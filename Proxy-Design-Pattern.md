# 代理模式

代理模式是一种结构设计模式，可让你为另一个对象提供替代品或占位符。代理对象控制对原始对象的访问，允许你在请求到达原始对象之前或之后执行某些操作。

## 结构

### 类图（静态结构）

类图待补充...

### 时序图（动态结构）

时序图待补充...

## 代码示例

结构图待补充...

## 优点

- 可以隐藏委托类（Service Object）的实现，你可以在客户不知情的情况下控制委托类（Control The Service Object）；
- 可以实现客户与委托类间的解耦，在不修改委托类代码的情况下能够做一些额外的处理；
- 符合开/闭原则。你可以引入新代理，而无需更改服务或客户端。

## 缺点

- 复杂度增加：由于需要引入很多新类，代码可能会变得更加复杂；
- 降低性能：服务的响应可能会延迟，因为中间多了代理类。

## 使用场景

- 延迟初始化（虚拟代理）。这是当你拥有一个重量级服务对象时，即使您只是偶尔需要它，但该对象始终处于运行状态，从而浪费了系统资源。
- 访问控制（保护代理）。
- 远程服务的本地执行（远程代理）。
- 记录请求（记录代理）。
- 缓存请求结果（缓存代理）。当你需要缓存客户端请求的结果并管理此缓存的生命周期时，特别是当结果非常大时。

## Proxy Pattern vs Decorator Pattern

**相同点：**

- 两种模式都建立在**组合**原则之上，其中一个对象应该将一些工作委托给另一个对象。

**不同点：**

## ∞、参考链接

- [Proxy pattern](https://en.wikipedia.org/wiki/Proxy_pattern) Wikipedia
- [Proxy](https://refactoring.guru/design-patterns/proxy)
- [Proxy Design Pattern](https://www.geeksforgeeks.org/proxy-design-pattern/#why-do-we-need-proxy-design-pattern)