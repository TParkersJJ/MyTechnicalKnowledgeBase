# SpringBoot 测试

测试是保证应用正确性和稳定性的关键部分，SpringBoot 提供了多种测试工具和注解，以便于进行集成测试、单元测试和功能测试。

## 导入测试依赖

首先需要导入测试依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

该依赖包含了常用的测试框架和工具：
- JUnit Jupiter (JUnit 5)
- Spring Test
- MockWebMvc
- AssertJ
- Hamcrest
- JSON Path

## 编写测试类

创建一个单元测试步骤：

1. **创建测试目录**：在 `src/test/java` 目录下创建与主代码相同的包结构。
2. **编写测试类**：使用 `@SpringBootTest` 注解加载 Spring 应用上下文。

```java
@SpringBootTest
public class MyServiceTests {
    
    @Autowired
    private MyService myService;
    
    @Test
    public void testPerformAction() {
        String result = myService.performAction();
        assertEquals("ExpectedResult", result);
    }
}
```

一个最简单的单元测试就创建完毕了。

## @SpringBootTest 注解

`@SpringBootTest` 注解用于加载完整的 Spring 应用上下文，适用于集成测试。它会启动整个 Spring 容器并注入所有需要的 Bean。

```java
@SpringBootTest
public class ServiceIntegrationTests {
    
    @Autowired
    private MyService myService;
    
    @Autowired
    private MyRepository myRepository;
    
    @Test
    public void testFullWorkflow() {
        // 测试完整的工作流程
    }
}
```

## @TestConfiguration 注解

在实际测试中，有时候需要测试场景中加载配置，`@TestConfiguration` 注解用于创建专门的测试配置类。这些配置类仅在测试上下文中有效，用于提供测试所需的额外 Bean。

```java
@TestConfiguration
public class TestConfig {

    @Bean
    public TestService testService() {
        return new TestService();
    }
}
```

然后在测试类中引入该配置：

```java
@SpringBootTest
@Import(TestConfig.class)
public class ServiceTests {

    @Autowired
    private TestService testService;

    @Test
    public void testService() {
        // 测试逻辑
    }
}
```

## @MockBean 注解

`@MockBean` 用于在 Spring 测试上下文中创建 Mock 对象，替代真实的 Bean。这对于隔离测试非常有用。

```java
@SpringBootTest
public class ControllerTests {
    
    @Autowired
    private MyController myController;
    
    @MockBean
    private MyService myService;
    
    @Test
    public void testWithMockedService() {
        when(myService.doSomething()).thenReturn("mocked result");
        
        String result = myController.doSomething();
        
        assertEquals("mocked result", result);
    }
}
```

## @WebMvcTest 注解

`@WebMvcTest` 用于只加载 Web 层的 Bean，进行控制器层的测试。它比 `@SpringBootTest` 更快，因为它不会加载整个应用上下文。

```java
@WebMvcTest(MyController.class)
public class ControllerTests {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private MyService myService;
    
    @Test
    public void testHelloEndpoint() throws Exception {
        mockMvc.perform(get("/api/hello"))
               .andExpect(status().isOk())
               .andExpect(content().string("Hello, World!"));
    }
}
```

## @DataBootTest 注解

对于数据访问层的测试，可以使用 `@DataBootTest` 来只加载数据访问相关的配置。

```java
@DataBootTest
public class RepositoryTests {
    
    @Autowired
    private MyRepository myRepository;
    
    @Test
    public void testFindById() {
        MyEntity entity = myRepository.findById(1L).orElse(null);
        assertNotNull(entity);
    }
}
```

## @ExtendWith 和自定义扩展

除了这些，还能使用 `@ExtendWith` 和自定义扩展，自定义扩展来添加额外的功能，如测试环境准备、清理操作等。

### 定义自定义扩展

```java
public class CustomExtension implements TestInstancePostProcessor, TestExecutionExceptionHandler {

    @Override
    public void postProcessTestInstance(Object testInstance, ExtensionContext context) {
        // Custom initialization
    }

    @Override
    public void handleTestExecutionException(ExtensionContext context, Throwable throwable) throws Throwable {
        // Custom exception handling
    }
}
```

### 在测试类中引入该扩展

```java
@ExtendWith(CustomExtension.class)
public class CustomExtensionTests {

    @Test
    public void testWithCustomExtension() {
        // Test logic
    }
}
```

## REST 控制器测试

测试 REST API 时，可以使用 `MockMvc` 来模拟 HTTP 请求：

```java
@WebMvcTest(MyRestController.class)
public class RestControllerTests {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private MyService myService;
    
    @Test
    public void testSubmitData() throws Exception {
        String jsonInput = "{\"name\": \"Alice\", \"age\": 30}";
        
        mockMvc.perform(post("/submit")
                .contentType(MediaType.APPLICATION_JSON)
                .content(jsonInput))
               .andExpect(status().isOk());
    }
}
```

## 相关概念

- [[SpringBoot]] - SpringBoot 框架概述
- [[SpringBoot 常用注解]] - SpringBoot 的各种注解
- [[SpringBoot 自动配置]] - 自动配置机制
