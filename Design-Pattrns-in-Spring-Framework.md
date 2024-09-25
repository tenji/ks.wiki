# Spring 中的设计模式

Spring 框架中广泛应用了各种设计模式，比如：

- Singleton Pattern (beans defined in spring config files are singletons by default)
- Factory Pattern
- Dependency Injection (DI)
- Builder Pattern
- Proxy Pattern (used heavily in `AOP`)
- Chain of Responsibility Pattern
- Observer Pattern
- Strategy Pattern
- Template Method Pattern

> AOP (Aspect-Oriented Programming) 的底层设计模式是 Proxy Pattern 还是 Decorator Pattern？

是 Proxy Pattern 代理模式。AOP 不管是静态代理还是动态代理，都需要生成代理类，而且用户并不感知这个代理类。

## Singleton Pattern

更多关于单例模式，[Singleton Design Pattern](https://github.com/tenji/ks/wiki/Singleton-Design-Pattern)

## Proxy Pattern

更多关于代理模式，[Proxy Design Pattern](https://github.com/tenji/ks/wiki/Proxy-Design-Pattern)

## ∞、参考链接

- [Top 7 Spring Boot Design Patterns Unveiled](https://stackademic.com/blog/top-7-spring-boot-design-patterns-unveiled-4a2569f8d324)