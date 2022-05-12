# Best Practices For Unit Testing In Java

单元测试是软件设计和实现的关键步骤。

可维护和可读的测试代码对于建立良好的测试覆盖率至关重要，这反过来又可以实现新功能和执行重构，而不必担心破坏某些东西。

## 一、Best Practices

### 1.1 General

### Test Close To The Reality

- Focus on Testing A Complete Vertical Slide
- Don’t Use In-Memory Databases For Tests

### Java/JVM

- Use AssertJ
- Avoid assertTrue() and assertFalse()
- Use JUnit5
- Mock Remote Service
- Use Awaitility for Asserting Asynchronous Code
- Spring Boot
- No Need to Bootstrap DI (Spring)

## 参考链接

- [Best Practices For Unit Testing In Java](https://www.baeldung.com/java-unit-testing-best-practices)
- [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/#dont-extend-existing-tests-to-just-test-one-more-tiny-thing)