# 策略模式

策略模式（Strategy/Policy Pattern）是一种行为软件设计模式，可以在运行时选择算法，可让你定义一系列算法，将每个算法放入单独的类中，并使它们的对象可互换。

## 结构

![strategy-structure](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/behavioral%20patterns/strategy%20pattern/strategy-structure.png)

## 代码样例

![](https://github.com/tenji/ks/blob/master/wiki/design%20pattern/behavioral%20patterns/strategy%20pattern/strategy-demo-structure.webp)

#### SortingContext 类（Context）

#### SortingStrategy 类（Strategy Interface）

```Java
public interface SortingStrategy {
    void sort(int[] array);
}
```

#### BubbleSortStrategy 类（Concrete Strategy1）

```Java

```

#### MergeSortStrategy 类（Concrete Strategy2）

#### QuickSortStrategy 类（Concrete Strategy3）

#### Driver Program

```Java

```

## Strategy Pattern in Jackson

## 优点

- 你可以在运行时交换对象内部使用的算法；
- 你可以将算法的实现细节与使用该算法的代码隔离开来；
- 你可以用组合代替继承；
- 符合开闭原则。你可以引入新策略，而无需更改上下文。

## 缺点

## 策略模式 vs 状态机模式

## 策略模式 vs 模板模式

## ∞、参考链接

- [Strategy](https://refactoring.guru/design-patterns/strategy)
- [Strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern)
- [Strategy Design Pattern](https://www.geeksforgeeks.org/strategy-pattern-set-1/)