# Best Practices For Unit Testing In Java

单元测试是软件设计和实现的关键步骤。

可维护和可读的测试代码对于建立良好的测试覆盖率至关重要，这反过来又可以实现新功能和执行重构，而不必担心破坏某些东西。

## 一、Best Practices

### 1.1 General

#### 1.1.1 Given, When, Then

一个测试应该包含三个由一个空行分隔的块。每个代码块都应该尽可能短。使用子功能来缩短这些块。

- Given (Input)：测试准备，例如创建数据或配置模拟
- When (Action)：调用你想测试的方法或动作
- Then (Output)：执行断言以验证操作的正确输出或行为

```Java
// Do
@Test
public void findProduct() {
    insertIntoDatabase(new Product(100, "Smartphone"));

    Product product = dao.findProduct(100);

    assertThat(product.getName()).isEqualTo("Smartphone");
}
```

#### 1.1.2 Use the Prefixes “actual*” and “expected*”
#### 1.1.3 Use Fixed Data Instead of Randomized Data

### 1.2 Write Small and Specific Tests

### 1.3 Self-Contained Tests

### 1.4 Dumb Tests Are Great: Compare the Output with Hard-Coded Values

### 1.5 Test Close To The Reality

#### 1.5.1 Focus on Testing A Complete Vertical Slide

使用 mock 单独测试每个类是一种常见的测试建议。但是，它有缺点：您没有在集成中测试所有类，并且内部重构会破坏所有测试，因为每个内部类都有一个测试。最后，您必须编写和维护多个测试。

#### 1.5.2 Don’t Use In-Memory Databases For Tests

### 1.6 Java/JVM

#### 1.6.1 Use AssertJ
#### 1.6.2 Avoid assertTrue() and assertFalse()
#### 1.6.3 Use JUnit5

JUnit5 是最先进的（单元）测试。它正在积极开发并提供许多强大的功能（如参数化测试、分组、条件测试、生命周期控制）。

- Use Parameterized Tests

    参数化测试允许使用不同的值多次重新运行单个测试。这样，您可以轻松地测试多个案例，而无需编写更多的测试代码。JUnit5 提供了很好的[方法](https://junit.org/junit5/docs/current/user-guide/#writing-tests-parameterized-tests)来使用 `@ValueSource`、`@EnumSource`、`@CsvSource` 和 `@MethodSource` 编写这些测试。

    ```Java
    // Do
    @ParameterizedTest
    @ValueSource(strings = ["§ed2d", "sdf_", "123123", "§_sdf__dfww!"])
    public void rejectedInvalidTokens(String invalidToken) {
        client.perform(get("/products").param("token", invalidToken))
                .andExpect(status().is(400))
    }

    @ParameterizedTest
    @EnumSource(WorkflowState::class, mode = EnumSource.Mode.INCLUDE, names = ["FAILED", "SUCCEEDED"])
    public void dontProcessWorkflowInCaseOfAFinalState(WorkflowState itemsInitialState) {
        // ...
    }
    ```

    我强烈建议广泛使用它们，因为您可以用最少的代码测试更多的案例。

- Group the Tests
- Readable Test Names with `@DisplayName` or Kotlin’s Backticks

#### 1.6.4 Mock Remote Service

    为了测试 HTTP 客户端，我们需要模拟远程服务。为此，我经常使用 [OkHttp](https://github.com/square/okhttp/tree/master/mockwebserver) 的 WebMockServer。替代方案是 [WireMock](http://wiremock.org/) 或 [Testcontainer](https://www.testcontainers.org/modules/mockserver/) 的 Mockserver。

    ```Java
    MockWebServer serviceMock = new MockWebServer();
    serviceMock.start();
    HttpUrl baseUrl = serviceMock.url("/v1/");
    ProductClient client = new ProductClient(baseUrl.host(), baseUrl.port());
    serviceMock.enqueue(new MockResponse()
        .addHeader("Content-Type", "application/json")
        .setBody("{\"name\": \"Smartphone\"}"));

    ProductDTO productDTO = client.retrieveProduct("1");

    assertThat(productDTO.getName()).isEqualTo("Smartphone");
    ```

#### 1.6.5 Use Awaitility for Asserting Asynchronous Code
#### 1.6.6 Spring Boot
#### 1.6.7 No Need to Bootstrap DI (Spring)

## 参考链接

- [Best Practices For Unit Testing In Java](https://www.baeldung.com/java-unit-testing-best-practices)
- [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/#dont-extend-existing-tests-to-just-test-one-more-tiny-thing)