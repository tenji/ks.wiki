# 状态模式

状态模式是一种行为软件设计模式，允许对象在其内部状态发生变化时改变其行为。这种模式接近有限状态机的概念（finite-state machines, FSM）。状态模式可以解释为策略模式，它能够通过调用模式接口中定义的方法来切换策略。

> 状态模式跟状态机是什么关系？

状态机是一种行为模型，它由有限数量的状态组成，因此也称为有限状态机（FSM）。状态模式（State Pattern）是实现状态机的其中一种方式，以下是状态机的几种实现方式：

- 嵌套开关（Nested Switch）
- 状态模式（State Pattern）
- 状态表（State Tables）

三种实现方式的细节，[传送门](https://github.com/tenji/ks/wiki/State-Design-Pattern#%E7%8A%B6%E6%80%81%E6%9C%BA%E7%9A%84%E4%B8%89%E7%A7%8D%E5%AE%9E%E7%8E%B0%E6%96%B9%E5%BC%8F)

## 一、结构

![state-structure](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/behavioral%20patterns/state%20pattern/state-structure.png)

## 二、代码样例

![state-demo-structure](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/behavioral%20patterns/state%20pattern/state-demo-structure.webp)

### Player 类（Context）

### State 类（State Interface）

### LockedState 类（ConcreteState1）

### ReadyState 类（ConcreteState2）

### PlayingState 类（ConcreteState3）

### Driver Program

```Java
```

## 优点

- 符合单一责任原则。将与特定状态相关的代码组织到单独的类中；
- 符合开/闭原则。引入新状态而不更改现有状态类或上下文；
- 通过消除庞大的状态机条件来简化上下文代码。（避免了复杂的条件嵌套）

> 符合开/闭原则吗？

这个解释是否有问题？引入新状态 NewConcreteState，不是可能会导致状态接口改变（比如新增了接口方法）或者老状态实现改变（比如需要转移到新状态）吗？

## 缺点

- 如果状态机只有几个状态或很少发生变化，那么应用该模式可能会有点杀鸡用牛刀了。

## 什么时候适合使用状态模式？

## 什么时候不适合使用状态模式？

- 行为简单同时状态很少：如果你的对象只有几个简单的状态且行为差异极小，则状态模式的开销超过了它的好处。在这种情况下，对象本身内更简单的条件逻辑可能就足够了；
- 性能关键场景：该模式可能会引入额外的对象创建和方法调用，可能会影响性能。如果性能至关重要，那么使用其它的实现方式（比如嵌套条件）可能更合适；

## 状态机的三种实现方式

### 嵌套开关（Nested Switch）
### 状态模式（State Pattern）
### 状态表（State Tables）

## 状态模式 vs 策略模式

关于两者的比较，[传送门](https://github.com/tenji/ks/wiki/Strategy-Design-Pattern#%E5%85%AD%E7%AD%96%E7%95%A5%E6%A8%A1%E5%BC%8F-vs-%E7%8A%B6%E6%80%81%E6%A8%A1%E5%BC%8F)

## 参考链接

- [State pattern](https://en.wikipedia.org/wiki/State_pattern) Wikipedia
- [State Design Pattern](https://www.geeksforgeeks.org/state-design-pattern/) geeksforgeeks
- [State](https://refactoring.guru/design-patterns/state)
- [State Design Pattern](https://sourcemaking.com/design_patterns/state)