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

相反，我建议专注于集成测试。 “集成测试”（或“组件测试”）是指将所有类放在一起（就像在生产中一样）并测试一个完整的 Vertical Slide，贯穿所有技术层（HTTP、业务逻辑、数据库）。这样，你正在测试的就是行为而不是实现。这些测试是准确的、接近生产的，并且对内部重构具有鲁棒性。理想情况下，我们只需要编写一个测试类。

尽管如此，单元测试还是很有用的，在某些情况下单元测试是更好的选择，或者将这两种方法结合起来是有意义的。但是，我的经验是集成测试在大多数情况下是更好和足够的选择。

#### 1.5.2 Don’t Use In-Memory Databases For Tests

使用内存数据库（[H2](https://h2database.com/html/main.html)、[HSQLDB](http://hsqldb.org/)、[Fongo](https://github.com/fakemongo/fongo)）进行测试会降低测试的可靠性和范围。内存数据库和生产中使用的数据库行为不同，可能返回不同的结果。因此，基于内存数据库的绿色测试并不能保证您的应用程序在生产中的正确行为。此外，你很容易遇到无法使用（或测试）某个（特定于数据库的）功能的情况，因为内存数据库不支持或跟实际数据库的表现不一致。

解决方案是针对真实数据库执行测试。幸运的是，[Testcontainers](https://www.testcontainers.org/) 库提供了一个很棒的 Java API，用于直接在测试代码中管理容器。

### 1.6 Java/JVM

#### 1.6.1 Use AssertJ

[AssertJ](http://joel-costigliola.github.io/assertj/) 是一个非常强大且成熟的断言库，具有流畅的类型安全 API、种类繁多的断言和描述性失败消息。你想做的每件事都有一个断言。这可以防止您在保持测试代码简短的同时使用循环和条件编写复杂的断言逻辑。这里有些例子：

```Java
assertThat(actualProduct)
        .isEqualToIgnoringGivenFields(expectedProduct, "id");

assertThat(actualProductList).containsExactly(
        createProductDTO("1", "Smartphone", 250.00),
        createProductDTO("1", "Smartphone", 250.00)
);

assertThat(actualProductList)
        .usingElementComparatorIgnoringFields("id")
        .containsExactly(expectedProduct1, expectedProduct2);

assertThat(actualProductList)
        .extracting(Product::getId)
        .containsExactly("1", "2");

assertThat(actualProductList)
        .anySatisfy(product -> assertThat(product.getDateCreated()).isBetween(instant1, instant2));

assertThat(actualProductList)
        .filteredOn(product -> product.getCategory().equals("Smartphone"))
        .allSatisfy(product -> assertThat(product.isLiked()).isTrue());
```

#### 1.6.2 Avoid assertTrue() and assertFalse()

避免简单的 `assertTrue()` 或 `assertFalse()` 断言，因为它们会产生神秘的失败消息：

```Java
// Don't 
assertTrue(actualProductList.contains(expectedProduct));
assertTrue(actualProductList.size() == 5);
assertTrue(actualProduct instanceof Product);
```

```Java
expected: <true> but was: <false>
```

取而代之的是，使用 AssertJ 的断言，它会产生很好的开箱即用的失败消息。

```Java
// Do
assertThat(actualProductList).contains(expectedProduct);
assertThat(actualProductList).hasSize(5);
assertThat(actualProduct).isInstanceOf(Product.class);
```

```Java
Expecting:
 <[Product[id=1, name='Samsung Galaxy']]>
to contain:
 <[Product[id=2, name='iPhone']]>
but could not find:
 <[Product[id=2, name='iPhone']]>
```

如果你真的需要检查布尔值，请考虑使用 AssertJ 的 [as()](http://joel-costigliola.github.io/assertj/assertj-core-features-highlight.html) 来改进失败消息。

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

[Awaitility](https://github.com/jayway/awaitility) 是一个用于测试异步代码的库。你可以很容易地定义一个断言被重试的频率，直到它最终失败。

```Java
private static final ConditionFactory WAIT = await()
        .atMost(Duration.ofSeconds(6))
        .pollInterval(Duration.ofSeconds(1))
        .pollDelay(Duration.ofSeconds(1));

@Test
public void waitAndPoll() {
    triggerAsyncEvent();
    WAIT.untilAsserted(() -> {
        assertThat(findInDatabase(1).getState()).isEqualTo(State.SUCCESS);
    });
}
```

这样，您可以避免在测试中使用脆弱的 `Thread.sleep()`。

但是，测试同步代码要容易得多。这就是为什么我们应该尝试将同步和异步代码分开以便分别测试它们。

#### 1.6.6 Spring Boot

Spring Boot 提供了强大的测试功能 - 比我在这篇文章中所能涵盖的更多。

#### 1.6.7 No Need to Bootstrap DI (Spring)

在许多情况下，使用 Spring 的测试功能是合适的。但是，启动 (Spring) DI 框架需要几秒钟才能开始测试。尤其是在测试的初始开发过程中，这会减慢反馈周期。



## 参考链接

- [Best Practices For Unit Testing In Java](https://www.baeldung.com/java-unit-testing-best-practices)
- [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/#dont-extend-existing-tests-to-just-test-one-more-tiny-thing)