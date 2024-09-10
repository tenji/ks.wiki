# 状态模式

状态模式是一种行为软件设计模式，允许对象在其内部状态发生变化时改变其行为。这种模式接近有限状态机的概念（finite-state machines, FSM）。状态模式可以解释为策略模式，它能够通过调用模式接口中定义的方法来切换策略。

> 状态模式跟状态机是什么关系？

状态机是一种行为模型，它由有限数量的状态组成，因此也称为有限状态机（FSM）。状态模式（State Pattern）是实现状态机的其中一种方式，以下是状态机的几种实现方式：

- 嵌套开关（Nested Switch）
- 状态模式（State Pattern）
- 状态表（State Tables）



## 结构

![state-structure](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/behavioral%20patterns/state%20pattern/state-structure.png)

## 代码样例

![state-demo-structure](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/behavioral%20patterns/state%20pattern/state-demo-structure.webp)

### VendingMachineContext 类（Context）

### VendingMachineState 类（State Interface）

### ReadyState 类（ConcreteState1）

### ProductSelectedState 类（ConcreteState2）

### PaymentPendingState 类（ConcreteState3）

### OutOfStockState 类（ConcreteState4）

### Driver Program

```Java
public class Main {
    public static void main(String[] args) {
        // Create context
        VendingMachineContext vendingMachine = new VendingMachineContext();
        // Set initial state
        vendingMachine.setState(new ReadyState());
        // Request state change
        vendingMachine.request();

        // Change state
        vendingMachine.setState(new ProductSelectedState());
        // Request state change
        vendingMachine.request();

        // Change state
        vendingMachine.setState(new PaymentPendingState());
        // Request state change
        vendingMachine.request();

        // Change state
        vendingMachine.setState(new OutOfStockState());
        // Request state change
        vendingMachine.request();
    }
}
```

## 优点

## 缺点

## 状态机的三种实现方式

## 状态模式 vs 策略模式

关于两者的比较，[传送门](https://github.com/tenji/ks/wiki/Strategy-Design-Pattern#%E5%85%AD%E7%AD%96%E7%95%A5%E6%A8%A1%E5%BC%8F-vs-%E7%8A%B6%E6%80%81%E6%A8%A1%E5%BC%8F)

## 参考链接

- [State pattern](https://en.wikipedia.org/wiki/State_pattern) Wikipedia
- [State Design Pattern](https://www.geeksforgeeks.org/state-design-pattern/) geeksforgeeks
- [State](https://refactoring.guru/design-patterns/state)
- [State Design Pattern](https://sourcemaking.com/design_patterns/state)