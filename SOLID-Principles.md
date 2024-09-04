# SOLID：面向对象设计的前 5 个原则

在软件编程中，SOLID 是五个设计原则的助记首字母缩写词，旨在使面向对象的设计更易于理解、灵活和可维护。这些原则建立了软件开发实践，并考虑随着项目的发展维护和扩展软件。采用这些实践还可以帮助避免代码异味、重构代码以及开发敏捷或自适应软件。

SOLID 代表：

- **S**ingle-responsibility Principle
- **O**pen-closed Principle
- **L**iskov Substitution Principle
- **I**nterface Segregation Principle
- **D**ependency Inversion Principle

## 一、起源

软件工程师兼讲师 Robert C. Martin 在他 2000 年关于软件 rot 的论文《设计原则和设计模式》中介绍了一系列原则。SOLID 缩写是 Michael Feathers 在 2004 年左右创造的。

## Single-responsibility Principle

...

## 二、Open-closed Principle (OCP)

开闭原则 (OCP) ：对象或实体应该对扩展开放，但对修改关闭。

## 三、Liskov Substitution Principle (LSP)

里氏替换原则：它基于“可替代性”的概念——面向对象编程中的一个原则，指出一个对象（例如类）可以被子对象（例如扩展第一个类的类）替换，而不会破坏程序。

### Java 样例

**Bad Example**

```Java
public class Bird {
    public void fly() {}
}
public class Duck extends Bird {}

public class Ostrich extends Bird{}
```

Ostrich 是鸟，但它不会飞，Ostrich 类是 Bird 类的子类型，但它不应该能够使用 fly 方法，这意味着我们打破了 LSP 原则。

**Good Example**

```Java
public class Bird {}
public class FlyingBird extends Bird {
    public void fly() {}
}
public class Duck extends FlyingBird {}
public class Ostrich extends Bird {}
```

## 四、Interface Segregation Principle (ISP)

...

## 五、Dependency Inversion Principle (DIP)

依赖倒置原则：实体必须依赖于抽象，而不是具体。它指出高级模块不能依赖于低级模块，但它们应该依赖于抽象。

### Java 样例

**Bad Example**

```Java

```



**Good Example**

```Java

```

### DIP 就是多态吗？

多态性确实在该原理中发挥了作用，但是多态不等于 DIP，而是**多态是用来实现倒置的**。

### DIP vs IoC vs DI

- IoC: Inversion of Control
- DI: Dependency Injection

简单汇总图待补充...

## ∞、参考链接

- [SOLID](https://en.wikipedia.org/wiki/SOLID) Wikipedia