# 观察者模式

在软件设计和工程中，观察者模式（Observer Pattern）是一种软件设计模式，其中称为主题的对象维护其依赖项（称为**观察者**）的列表，并通常通过调用它们的某个方法自动通知它们任何状态更改。观察者模式通常用于在事件驱动（event-driven）软件中实现分布式事件处理（event-handling）系统。

## 结构

### 类图（静态结构）

### 时序图（动态结构）

## 代码示例

## 优点

- 符合开/闭原则。你可以引入新的订阅者类，而无需更改发布者的代码（如果有发布者接口，则反之亦然）；
- 可以在运行时建立对象之间的关系；
- 适合事件处理。观察者模式经常用于事件处理系统，当系统中发生事件时，观察者（监听者）可以对这些事件做出反应，而不需要事件源明确了解观察者。

## 缺点

## 观察者模式 vs 反应器模式（Reactor Pattern）

Reactor 使用观察者模式来处理事件，其中事件处理程序会收到更改通知。

## ∞、参考链接

- [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern)
- [Observer](https://refactoring.guru/design-patterns/observer)