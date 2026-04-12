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

自动注入 Spring 管理的 Bean。可以用于构造函数、字段或 setter 方法。

```java
@Service
public class MyService {
    private final MyRepository myRepository;
    
    @Autowired
    public MyService(MyRepository myRepository) {
        this.myRepository = myRepository;
    }
}
```

## @Component

标记 Spring 组件，使其能够被自动扫描和管理。`@Component` 为标记通用的 Spring 组件。

```java
@Component
public class MyComponent {
    // 通用组件
}
```

## @Service

标记 Spring 业务组件，用于业务逻辑处理。

```java
@Service
public class MyService {
    // 业务逻辑
}
```

## @Repository

标记 Spring 数据访问组件，用于数据持久化。

```java
@Repository
public class MyRepository {
    // 数据访问逻辑
}
```

## @Configuration

标记 Spring 配置类，用于配置 Spring 容器、配置 Bean。

```java
@Configuration
public class AppConfig {
    @Bean
    public MyBean myBean() {
        return new MyBean();
    }
}
```

## @Bean

在配置类中定义 Bean 方法，Spring 管理这些 Bean 的生命周期。

```java
@Bean
public MyBean myBean() {
    return new MyBean();
}
```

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
