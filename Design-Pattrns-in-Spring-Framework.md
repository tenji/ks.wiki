# Spring 中的设计模式

Spring 框架中广泛应用了各种设计模式，比如：

- **Singleton Pattern (beans defined in spring config files are singletons by default)**
- **Factory Pattern**
- Dependency Injection (DI)
- **Builder Pattern**
- **Proxy Pattern (used heavily in `AOP`)**
- Chain of Responsibility Pattern
- Observer Pattern
- Strategy Pattern
- Template Method Pattern

> AOP (Aspect-Oriented Programming) 的底层设计模式是 Proxy Pattern 还是 Decorator Pattern？

是 Proxy Pattern 代理模式。AOP 不管是静态代理还是动态代理，都需要生成代理类，而且用户并不感知这个代理类。

## Singleton Pattern

更多关于单例模式，[Singleton Design Pattern](https://github.com/tenji/ks/wiki/Singleton-Design-Pattern)

## Factory Pattern

### 使用示例

### 原理

## Builder Pattern

在 Spring Boot 中，Builder 模式通常用于创建复杂对象，通过提供一种优雅的方式来使用多个可选参数或配置来构造它们。尽管 Builder 模式本身并未在 Spring Boot 中明确实现为设计模式，但开发人员经常使用它来构建复杂对象或配置组件。

### 使用示例

Spring Boot 中的构建器可以使用多种方法实现，包括使用 Lombok 的 `@Builder` 注释，或手动创建自定义构建器类。以下是示例：

```Java
import lombok.Builder;  
import lombok.Data;  
  
@Data  
@Builder  
public class User {  
    private String username;  
    private String email;  
    private int age;  
    // Other fields  
}
```

使用 Lombok 的 `@Builder` 注解，会自动为 User 类生成一个构建器类，从而可以流畅地构造 User 对象：

```Java
User user = User.builder()  
    .username("john_doe")  
    .email("john@example.com")  
    .age(30)  
    .build();

```

### 原理

使用 Lombok 的 `@Builder` 注解相当于以下的代码实现：

```Java
public class User {  
    private String username;  
    private String email;  
    private int age;  
  
    private User(Builder builder) {  
        this.username = builder.username;  
        this.email = builder.email;  
        this.age = builder.age;  
        // Set other fields  
    }  
  
    // Getters for User fields  
  
    public static class Builder {  
        private String username;  
        private String email;  
        private int age;  
  
        public Builder username(String username) {  
            this.username = username;  
            return this;  
        }  
  
        public Builder email(String email) {  
            this.email = email;  
            return this;  
        }  
  
        public Builder age(int age) {  
            this.age = age;  
            return this;  
        }  
  
        public User build() {  
            return new User(this);  
        }  
    }  
  
    // Other methods  
}
```

自定义 Builder 的用法：

```Java
User user = new User.Builder()  
    .username("john_doe")  
    .email("john@example.com")  
    .age(30)  
    .build();
```

Builder 模式有助于创建具有流畅且可读的界面的复杂对象，允许创建具有特定配置的对象，同时保持 Spring Boot 应用程序内的灵活性和可读性。

## Proxy Pattern

在 Spring Boot 中，代理模式用于面向方面编程 (AOP) 框架内，以便将横切关注点应用于组件，而无需修改其核心逻辑。AOP 允许开发人员将关注点（例如日志记录、安全性、缓存）与主要业务逻辑分开，从而促进模块化和可重用性。

### 使用示例

通过 Spring Boot 的 AOP 实现代理模式的步骤：

1. 创建一个切面（Aspect）：

    切面包含了定义要采取什么操作以及在何处应用这些操作的建议。

```Java
import org.aspectj.lang.annotation.Aspect;  
import org.aspectj.lang.annotation.Before;  
  
@Aspect  
@Component  
public class LoggingAspect {  
      
    @Before("execution(* com.example.service.*.*(..))")  
    public void beforeServiceMethods() {  
        // Logic to be executed before service methods  
        System.out.println("Logging before service methods...");  
    }  
}
```

2. 定义切入点（Pointcuts）：

    切入点指定了应该应用 Advice（cross-cutting concern）的位置。在上面的例子中，切入点表达式 `(execution(* com.example.service.*.*(..)))` 针对 `com.example.service` 包中的所有方法。

3. 应用建议（Advice）：

    建议（Advice）定义了在方法调用之前、之后或周围应执行的行为。在这种情况下，`@Before` advice 在调用目标方法之前执行日志记录逻辑。

4. 启用切面自动代理（Auto-Proxying）：

    确保在 Spring Boot 应用程序中启用了 AOP。使用 `@EnableAspectJAutoProxy` 等注释时，它通常默认启用。

```Java
import org.aspectj.lang.annotation.Aspect;  
import org.aspectj.lang.annotation.Before;  
  
@Aspect  
@Component  
public class LoggingAspect {  
      
    @Before("execution(* com.example.service.*.*(..))")  
    public void beforeServiceMethods() {  
        // Logic to be executed before service methods  
        System.out.println("Logging before service methods...");  
    }  
}
```

5. 将切面（Aspect）应用于目标组件（Components）：

    使用 `@Service`、`@Repository` 或 `@Controller` 等注释来注释目标组件或方法，以便让 Spring 知道该方面应该应用于哪些 bean。

### 原理

更多关于代理模式，[Proxy Design Pattern](https://github.com/tenji/ks/wiki/Proxy-Design-Pattern)

## ∞、参考链接

- [Top 7 Spring Boot Design Patterns Unveiled](https://stackademic.com/blog/top-7-spring-boot-design-patterns-unveiled-4a2569f8d324)