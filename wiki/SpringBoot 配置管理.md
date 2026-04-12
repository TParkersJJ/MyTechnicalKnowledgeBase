# SpringBoot 配置管理

SpringBoot 支持 `application.properties` 和 `application.yml` 两种格式的配置文件，通常放置在 `src/main/resources` 目录下。

## 配置文件格式

### application.properties

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret

myapp.name=MyApplication
myapp.maxAttempts=5
```

### application.yml (YAML)

```yaml
server:
  port: 8080

spring:
  # 数据源配置
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    password: secret

# 自定义属性
myapp:
  name: MyApplication
  maxAttempts: 5
```

## 读取配置的方式

### @Value 注解

使用 `@Value` 注解可以将配置文件中的单个属性注入到 Bean 的字段中：

```java
@Component
public class MyComponent {
    @Value("${myapp.name}")
    private String appName;
}
```

### @ConfigurationProperties 注解

使用 `@ConfigurationProperties` 注解将配置文件中的属性绑定到 Java 类中，能够将复杂配置集中管理：

```java
@ConfigurationProperties(prefix = "myapp")
public class MyAppProperties {
    private String name;
    private int maxAttempts;

    // getters and setters
}
```

## 配置加载优先级

SpringBoot 配置的加载优先级由高到低依次为：

1. **命令行参数**：命令行参数的配置优先级最高。当你启动 SpringBoot 应用时，可以通过命令行传递配置参数，这些参数会覆盖其他来源的配置。

   ```bash
   java -jar myapp.jar -Dserver.port=9090
   ```

2. **环境变量**：环境变量的配置优先级低于命令行参数，但高于 `application.properties` 和 `application.yml` 文件。环境变量通常用于在操作系统级别定义配置，例如在生产环境中。

   ```bash
   export SERVER_PORT=9090
   ```

3. **application.properties 或 application.yml 文件**：这些文件通常位于 `src/main/resources` 目录下，提供了默认的配置。这些配置会被加载到应用程序上下文中，但它们的优先级低于命令行参数和环境变量。

4. **系统属性**：系统属性通过 `System.setProperty` 方法设置，优先级最低。这些属性可以在应用启动时或者在 JVM 启动时通过 `-D` 参数设置。

   ```java
   System.setProperty("server.port", "9090");
   ```

## Profile 配置

可以使用 `application-{profile}.properties` 或 `application-{profile}.yml` 文件为不同的环境提供特定的配置。通过设置 `spring.profiles.active` 属性来激活特定的环境配置。

### 示例配置

**application.properties**:
```properties
server.port=8081
spring.profiles.active=dev
```

**application-dev.properties**:
```properties
server.port=8081
myapp.feature=enabled
```

**application-prod.properties**:
```properties
server.port=80
myapp.feature=disabled
```

这样 SpringBoot 会根据激活的 `profile` 加载对应的配置文件。

## @Profile 注解

使用 `@Profile` 注解也能实现环境控制。`@Profile` 注解允许在特定的 `profile` 激活时创建 Bean 或配置类。结合 `@Configuration` 使用，可以在不同的环境中加载不同的 Bean 配置。

```java
@Configuration
@Profile("dev")
public class DevConfiguration {
    @Bean
    public MyBean myBean() {
        return new MyBean("Development Bean");
    }
}
```

## @Conditional 注解

使用 `@Conditional` 注解允许根据条件决定是否加载配置。可以结合自定义条件来实现复杂的条件加载逻辑。

```java
public class OnCustomCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        // 逻辑判断
        return "true".equals(System.getProperty("custom.condition"));
    }
}

@Configuration
@Conditional(OnCustomCondition.class)
public class CustomConditionConfiguration {
    @Bean
    public CustomBean customBean() {
        return new CustomBean();
    }
}
```

## 相关概念

- [[SpringBoot]] - SpringBoot 框架概述
- [[SpringBoot 常用注解]] - SpringBoot 的各种注解
- [[SpringBoot 自动配置]] - 自动配置机制
