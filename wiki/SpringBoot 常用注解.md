# SpringBoot 常用注解

在 SpringBoot 开发中，常用的注解简化了配置和开发流程。以下是主要的注解说明：

## @SpringBootApplication

标注在启动类上，是一个复合注解，综合了以下三个注解：

- `@Configuration` - 标记配置类
- `@EnableAutoConfiguration` - 启用自动配置
- `@ComponentScan` - 组件扫描

用于自动配置和组件扫描。通常将应用的主类放在根包中，SpringBoot 就会自动扫描并加载所有需要的组件和配置。

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

## @RestController

是一个组合注解，结合了 `@Controller` 和 `@ResponseBody`。用于定义控制器类，并将返回的对象自动转换为 JSON 或 XML 格式，简化了 RESTful API 的开发。

```java
@RestController
@RequestMapping("/api")
public class MyController {
    @GetMapping("/hello")
    public String sayHello() {
        return "Hello, World!";
    }
}
```

## @Controller

用于定义一个 SpringMVC 控制器类，它的主要目的是处理 Web 请求并返回视图，如 JSP、Thymeleaf 模板等。

```java
@Controller
public class MyController {
    @GetMapping("/home")
    public String home() {
        return "home"; // 返回视图名（例如 home.html）
    }
}
```

## @RequestMapping

映射 HTTP 请求到控制器的方法。支持不同的请求方法（GET、POST 等），其衍生注解为 `@GetMapping`、`@PostMapping`、`@PutMapping`、`@DeleteMapping`。

```java
@RestController
public class MyController {
    @RequestMapping(value = "/hello", method = RequestMethod.GET)
    public String getHello() {
        return "Hello, GET!";
    }
}
```

## @RequestBody

将 HTTP 请求体的内容绑定到方法参数上。通常用于 POST 请求，当请求的内容是 JSON、XML 或其他类型的数据时，可以通过 `@RequestBody` 注解将其自动转换为 Java 对象。

```java
@RestController
public class MyRestController {
    @PostMapping("/submit")
    public String submitData(@RequestBody MyRequestData data) {
        // 处理数据
        return "Data received: " + data.toString();
    }
}
```

## @ResponseBody

将方法的返回值直接写入 HTTP 响应体中。常用于控制器方法，以使得返回的数据，通常是 JSON 或 XML，能够被自动序列化并发送给客户端。

```java
@Controller
@ResponseBody
@RequestMapping("/api")
public class MyRestController {
    @GetMapping("/info")
    public MyResponseData getInfo() {
        return new MyResponseData("Alice", 30);
    }
}
```

## @Autowired

自动注入 Spring 管理的 Bean。它的作用是“把容器里已有的 Bean 递进来”，本身不负责注册 Bean；注册靠 `@Component` / `@Bean`。它不是类级注解，可以标在构造器、字段、Setter/普通方法、方法参数上，不能标在类上。

注入的本质是依赖由外部传入，而不是类自己 `new`；既不注入也不自己 `new` 的字段通常是 `null`。

```java
@Service
public class MyService {
    private final MyRepository myRepository;

    @Autowired  // 只有一个构造器时可省略
    public MyService(MyRepository myRepository) {
        this.myRepository = myRepository;
    }
}
```

### 什么时候可以省略 `@Autowired`

- **只有一个构造器**：Spring 4.3+ 会自动用这个构造器注入，`@Autowired` 可省略（推荐写法）。
- **`@Bean` 方法参数**：Spring 自动按类型注入，不需要标注。

```java
@Bean
public OrderClient orderClient(PaymentService paymentService) {
    return new OrderClient(paymentService);
}
```

### 什么时候必须写 `@Autowired`

- **字段注入**：不写就是 `null`。
- **Setter / 普通方法注入**。
- **多个构造器**：用 `@Autowired` 指定 Spring 用哪个；都不标且没有无参构造器会启动失败。
- **普通方法的参数注入**。

```java
@Autowired
private PaymentService paymentService;

@Autowired
public void setPaymentService(PaymentService paymentService) {}

@Autowired
public void init(PaymentService paymentService) {}
```

### 多个候选 Bean 与可选依赖

- 同类型有多个 Bean 时，配合 `@Qualifier("beanName")` 或 `@Primary` 指定用哪个。
- 依赖可选时用 `@Autowired(required = false)` 或 `Optional<T>`。

```java
@Autowired
@Qualifier("wechatPayService")
private PaymentService paymentService;
```

### 注入的对象是谁创建的？

注入进去的不是新对象，也不是拷贝，而是容器里那个 Bean 实例的**引用**。对象本身由 Spring 按注册信息创建：
![[Pasted image 20261129165723.png]]-fƒ `@Component` / `@Service` 注册实现类：Spring 调用该类的构造器 `new`，构造器参数也是它先从容器里找好的 Bean，找不到就继续递归创建。
- `@Bean` 注册：Spring 调用 `@Bean` 方法，方法返回的对象就是 Bean；`new` 写在方法里，但方法由 Spring 调用。

```java
@Component
public class AlipayService implements PaymentService {
    private final AuditClient auditClient;

    public AlipayService(AuditClient auditClient) { // Spring 调用这个构造器
        this.auditClient = auditClient;
    }
}
```

```java
@Bean
public PaymentService paymentService() {
    return new AlipayService(new AuditClient()); // 方法由 Spring 调用
}
```

要点：

- 字段存的是对象引用，不是整个对象的拷贝。
- 默认单例下，整个容器只有一个实例，注入拿到的是同一个引用。
- `PaymentService` 是接口时，Spring 按唯一实现 / `@Primary` / `@Qualifier` 选实现类。
- 开启事务、AOP、缓存时，注入的可能是代理对象，代理内部包着真实实例。

一句话：**Bean 实例由 Spring 按注册信息创建，创建好放进单例池；注入只是把这个实例的引用递给依赖方。**

## @Component

标记 Spring 组件，使其能够被自动扫描和管理。`@Component` 是最基础的 stereotype，`@Service`、`@Repository`、`@Controller`、`@Configuration` 都是它的特化。它只表达“这是容器管理的组件”，不表达分层语义。

```java
@Component
public class MyComponent {
    // 通用组件
}
```

## @Service

标记 Spring 业务组件，用于业务逻辑处理。它在功能上基本等同于 `@Component`，源码上就是 `@Component` 的特化；换成 `@Component` 通常不影响运行，区别主要在语义标注，便于阅读和基于注解的切面匹配。

```java
@Service
public class MyService {
    // 业务逻辑
}
```

## @Repository

标记 Spring 数据访问组件，用于数据持久化。它同样是 `@Component` 的特化，并额外提供持久化异常转换（把底层异常转为 Spring 的 `DataAccessException`）。

```java
@Repository
public class MyRepository {
    // 数据访问逻辑
}
```

## @Configuration

标记 Spring 配置类，用于配置 Spring 容器、配置 Bean。`@Configuration` 本身也会被注册为 Bean，且源码上是 `@Component` 的特化。默认 `proxyBeanMethods = true` 会生成 CGLIB 代理，保证配置类中 `@Bean` 方法互相调用时返回容器中的同一个单例；如果不需要互调，可设 `false` 采用轻量模式（此时 `@Bean` 方法互调就是普通 Java 调用）。

```java
@Configuration
public class AppConfig {
    @Bean
    public MyBean myBean() {
        return new MyBean();
    }
}
```

轻量模式示例：

```java
@Configuration(proxyBeanMethods = false)
public class AppConfig {
    @Bean
    public MyBean myBean() {
        return new MyBean();
    }
}
```

## @Bean

在配置类（或 `@Component` 类）中定义 Bean 方法，Spring 调用该方法并把**返回值**注册为 Bean。`@Bean` 是方法级注解；适合注册第三方库的类、需要复杂构造或条件判断的对象。

```java
@Bean
public MyBean myBean() {
    return new MyBean();
}
```

### Bean 名称从哪里来

`@Bean` 返回值在容器里的名字叫 **Bean 名称**，默认取**方法名**，与方法内部的局部变量名无关。它相当于容器单例缓存 `singletonObjects` 里的 key。

```java
@Bean
public PaymentService paymentService() {
    PaymentService ps = new AlipayService(); // ps 只是局部变量，Spring 不关心
    return ps;
}
```

上面注册的 Bean 名叫 `paymentService`，不是 `ps`。

可以用 `@Bean` 的 `name`（或等价的 `value`）改名字：

```java
@Bean("alipay")
public PaymentService paymentService() {
    return new AlipayService();
}
```

现在 Bean 名叫 `alipay`。

Bean 名称什么时候有用：

- 只有一个同类型 Bean 时，按类型注入即可，名字不影响。
- 同类型多个 Bean 时，用 `@Qualifier("alipay")` 指定；字段名/参数名恰好等于 Bean 名时，Spring 也会用它做兜底匹配。

```java
@Autowired
@Qualifier("alipay")
private PaymentService paymentService;
```

## @Component / @Service / @Configuration / @Bean 的区别

`@Component`、`@Service`、`@Configuration` 都是类级注解，会被组件扫描发现；`@Bean` 是方法级注解，注册的是方法返回值。

| 注解 | 作用级别 | 本质 | 典型用途 | 关键差异 |
| --- | --- | --- | --- | --- |
| `@Component` | 类 | 基础 stereotype | 任意需要被容器管理的组件 | 最通用，没有分层语义 |
| `@Service` | 类 | `@Component` 的特化 | 业务逻辑层 | 核心功能几乎一样，主要是语义标注；可被切面按注解匹配 |
| `@Configuration` | 类 | `@Component` 的特化 + 配置源 | 集中定义 `@Bean` | 默认 CGLIB 代理，保证 `@Bean` 互调拿到同一个单例；类本身也是 Bean |
| `@Bean` | 方法 | 工厂方法声明 | 第三方类、复杂构造、条件创建 | 注册的是方法返回值；Bean 名默认方法名 |

同类特化还有 `@Controller` / `@RestController`（Web 层）。

## @Value

从配置文件中注入值到字段，允许应用程序灵活地读取外部配置。

```java
@Component
public class MyComponent {
    @Value("${my.property}")
    private String myProperty;
}
```

## @ConfigurationProperties

用于将配置文件中的属性映射到 Java 类中。这样，配置可以作为一个 Java Bean 进行管理，便于在应用中使用。

```java
@ConfigurationProperties(prefix = "myapp")
public class MyAppProperties {
    private String name;
    private int maxAttempts;
    
    // getters and setters
}
```

对应的配置文件：
```properties
myapp.name=MyApplication
myapp.maxAttempts=5
```

## @Conditional

用于根据条件判断是否应用特定的配置。`@Conditional` 注解的核心是通过 Condition 接口的实现来控制 Bean 的创建。Spring 在启动时会检查这些条件，只有当所有条件都满足时，相关的 Bean 才会被注册到 Spring 容器中。

```java
public class CustomCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        // 自定义条件逻辑
        String property = context.getEnvironment().getProperty("custom.property");
        return "expectedValue".equals(property);
    }
}
```

## 相关概念

- [[SpringBoot]] - SpringBoot 框架概述
- [[SpringBoot 自动配置]] - 自动配置机制详解
- [[SpringBoot 配置管理]] - 配置管理相关内容
- [[JavaBean 与 SpringBoot Bean 的区别]] - `@Component`、`@Bean` 注册的对象为何是 Spring Bean
