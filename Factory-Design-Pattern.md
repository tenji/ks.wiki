# 工厂模式

Java 里边共有 23 种设计模式而工厂模式就有三种，它们分别是：

- 简单工厂模式（并不在 23 种模式之中）
- 工厂方法模式
- 抽象工厂模式（不常用）

其中我们通常所说的工厂模式指的是工厂方法模式，工厂方法模式是日常开发中使用频率最高的一种设计模式，甚至在 Android 的源码中也是随处可见。

## 一、简单工厂模式（Simple Factory Pattern）

简单工厂模式不是一个正式的设计模式，但它是工厂模式的基础。它使用一个单独的工厂类来创建不同的对象，根据传入的参数决定创建哪种类型的对象。

### 结构

待补充...

### 代码示例

```Java
public interface Vehicle {
    void printVehicle();
}

class TwoWheeler implements Vehicle {

    @Override
    public void printVehicle() {
        System.out.println("I am two wheeler");
    }
}

class FourWheeler implements Vehicle {

    @Override
    public void printVehicle() {
        System.out.println("I am four wheeler");
    }
}

// Factory class
class VehicleFactory {

    public static Vehicle getVehicle(int type) {
        private Vehicle vehicle;

        if (type == 1) {
            vehicle = new TwoWheeler();
        } else if (type == 2) {
            vehicle = new FourWheeler();
        } else {
            vehicle = null;
        }

        return vehicle;
    }
}

// Driver program
public class GFG {
    public static void main(String[] args) {

        Vehicle vehicle = VehicleFactory.getVehicle(1);
        if (vehicle != null) {
            vehicle.printVehicle();
        }
    }
}
```

> 简单工厂模式符合 OCP 吗？

不符合。

开放封闭原则（OCP，Open Closed Principle）的定义：In object-oriented programming, the open–closed principle (OCP) states "software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification".

### 优点

- 封装（Encapsulation）：它对客户端代码**隐藏了具体的产品类**，从而减少了代码对特定实现的依赖。这提高了可维护性并减少了耦合；
- 解耦（Decoupling）：简单工厂模式提供专门的工厂类用于创建对象，它将**对象创建逻辑与使用这些对象的客户端代码分开**。这使得代码更加灵活和可维护，因为创建过程的更改不需要修改客户端代码。

### 缺点

不符合“开闭原则”，**每次添加新产品就需要修改工厂类**。在产品类型较多时，有可能造成工厂逻辑过于复杂，不利于系统的扩展维护，并且工厂类集中了所有产品创建逻辑，一旦不能正常工作，整个系统都要受到影响。为了解决简单工厂模式的问题，出现了工厂方法模式。

## 二、工厂方法模式（Factory Method Pattern）

工厂方法模式定义了一个创建对象的接口，但由子类决定实例化哪个类。工厂方法**将对象的创建延迟到子类**。工厂方法模式是简单工厂的进一步深化， 在工厂方法模式中，我们不再提供一个统一的工厂类来创建所有的对象，而是针对不同的对象提供不同的工厂。也就是说**每个对象都有一个与之对应的工厂**。

### 结构

待补充...

### 代码示例

```Java
public interface Vehicle {
    void printVehicle();
}

class TwoWheeler implements Vehicle {

    @Override
    public void printVehicle() {
        System.out.println("I am two wheeler");
    }
}

class FourWheeler implements Vehicle {

    @Override
    public void printVehicle() {
        System.out.println("I am four wheeler");
    }
}

// Factory Interface
interface VehicleFactory {
    Vehicle createVehicle();
}

// Concrete Factory for TwoWheeler
class TwoWheelerFactory implements VehicleFactory {

    @Override
    public Vehicle createVehicle() {
        return new TwoWheeler();
    }
}

// Concrete Factory for FourWheeler
class FourWheelerFactory implements VehicleFactory {

    @Override
    public Vehicle createVehicle() {
        return new FourWheeler();
    }
}

// Driver program
public class GFG {
    public static void main(String[] args) {
        VehicleFactory twoWheelerFactory = new TwoWheelerFactory();
        Vehicle twoWheeler = twoWheelerFactory.createVehicle();
        twoWheeler.printVehicle();

        VehicleFactory fourWheelerFactory = new FourWheelerFactory();
        Vehicle fourWheeler = fourWheelerFactory.createVehicle();
        fourWheeler.printVehicle();
    }
}
```

### 工厂方法模式 vs 模板方法模式

> 工厂方法模式是模板方法模式（Template Method Pattern）的一种特例吗？

更多关于模板方法模式，[传送门](https://github.com/tenji/ks/wiki/Template-Method-Design-Pattern)

### 优点

- 解耦（Decoupling）：它将对象创建逻辑与使用这些对象的客户端代码分开。这使得代码更加灵活和可维护，因为创建过程的更改不需要修改客户端代码；
- 可扩展性（Extensibility）：无需更改客户端代码即可轻松引入新产品类型。您只需创建一个新的 Concrete Creator 子类并实现工厂方法即可生产新产品；
- 代码可重用性（Code Reusability）：工厂方法可以在需要创建对象的应用程序的不同部分中重用。这促进了对象创建逻辑的集中和重用；
- 封装（Encapsulation）：它对客户端代码隐藏了具体的产品类，从而减少了代码对特定实现的依赖。这提高了可维护性并减少了耦合。

### 缺点

- 增加复杂性（Increased Complexity）：它引入了额外的类和接口，添加了一个抽象层，可以使代码更难以理解和维护，特别是对于那些不熟悉该模式的人来说；
- 开销（Overhead）：使用多态性和动态绑定可能会对性能产生轻微影响，尽管这在大多数应用程序中通常可以忽略不计；
- 对具体子类的依赖（Dependency on Concrete Subclasses）：客户端代码仍然依赖于抽象 Creator 类，需要了解其具体子类才能进行正确的工厂方法调用；
- 过度使用的可能性（Potential for Overuse）：明智地使用工厂方法模式以避免过度设计应用程序非常重要。简单的对象创建通常可以直接处理，而不需要工厂。

### 实际使用场景

- Creational Frameworks:
    - JDBC（Java 数据库连接）广泛使用工厂来创建连接、语句和结果集。像 Spring 和 Guice 这样的依赖注入框架严重依赖工厂来创建和管理 bean。
- Logging Frameworks:
    - Log4j 和 Logback 等日志记录框架使用工厂来创建具有不同配置的记录器，从而能够控制日志记录级别和输出目的地。比如：`org.apache.log4j.spi.LoggerFactory`
- Serialization and Deserialization:
    - 对象序列化框架通常使用工厂从序列化数据创建对象，支持不同的序列化格式和版本控制。
- Game Development:
   - 游戏引擎通常使用工厂来创建不同类型的游戏对象、角色和关卡，从而促进代码组织和灵活性。

## 三、抽象工厂模式（Abstract Factory Pattern）

抽象工厂模式提供一个创建一系列相关或互相依赖对象的接口，而无需指定它们具体的类。这个模式最不好理解，而且在实际应用中局限性也蛮大的，因为这个模式并不符合开闭原则。实际开发还需要做好权衡。抽象工厂模式是工厂方法的仅一步深化，在这个模式中的工厂类不单单可以创建一个对象，而是可以创建一组对象。这是和工厂方法最大的不同点。

### 结构

待补充...

### 代码示例

```Java
```

## 四、工厂方法模式 vs 抽象工厂模式

1. 工厂方法只有一个抽象产品类和一个抽象工厂类，但可以派生出多个具体产品类和具体工厂类，每个具体工厂类只能创建一个具体产品类的实例；
2. 抽象工厂模式拥有多个抽象产品类（产品族）和一个抽象工厂类，每个抽象产品类可以派生出多个具体产品类；抽象工厂类也可以派生出多个具体工厂类，同时每个具体工厂类可以创建多个具体产品类的实例。

> 什么是产品等级和产品族？

## ∞、参考链接

- [Open–closed principle](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle) Wikipedia
- [Factory Method Design Pattern](https://sourcemaking.com/design_patterns/factory_method)
- [Abstract Factory Design Pattern](https://sourcemaking.com/design_patterns/abstract_factory)
- [Factory method Design Pattern](https://www.geeksforgeeks.org/factory-method-for-designing-pattern/) geeksforgeeks
- [Abstract Factory Pattern](https://www.geeksforgeeks.org/abstract-factory-pattern/) geeksforgeeks
- [Factory Comparison](https://refactoring.guru/design-patterns/factory-comparison)