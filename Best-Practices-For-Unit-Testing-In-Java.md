# Best Practices For Unit Testing In Java

单元测试是软件设计和实现的关键步骤。

可维护和可读的测试代码对于建立良好的测试覆盖率至关重要，这反过来又可以实现新功能和执行重构，而不必担心破坏某些东西。

## 一、Best Practices

### 1.1 General

- Given, When, Then
- Use the Prefixes “actual*” and “expected*”
- Use Fixed Data Instead of Randomized Data

### Write Small and Specific Tests

### Test Close To The Reality

- Focus on Testing A Complete Vertical Slide
- Don’t Use In-Memory Databases For Tests

### Java/JVM

- Use AssertJ
- Avoid assertTrue() and assertFalse()
- Use JUnit5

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
- Mock Remote Service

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

- Use Awaitility for Asserting Asynchronous Code
- Spring Boot
- No Need to Bootstrap DI (Spring)

## 参考链接

- [Best Practices For Unit Testing In Java](https://www.baeldung.com/java-unit-testing-best-practices)
- [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/#dont-extend-existing-tests-to-just-test-one-more-tiny-thing)