# SpringBoot 自动配置

SpringBoot 的自动配置通过条件化配置和扫描机制来简化应用设置。其核心原理是在应用启动时，根据类路径中的依赖和环境条件，自动加载并配置相应的组件。

## 自动配置原理

### @SpringBootApplication 注解

应用的启动类通常使用 `@SpringBootApplication` 注解标注：

```java
@SpringBootApplication
public class SpringBootExampleApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootExampleApplication.class, args);
    }
}
```

这是一个复合注解，由以下注解构成：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = {
        @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
        @Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class) })
public @interface SpringBootApplication {}
```

### @SpringBootConfiguration

核心注解是 `@Configuration` 的作用是将类标记为配置类，可以定义 `@Bean` 方法来创建和配置 Spring 容器中的 Bean。

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Configuration
public @interface SpringBootConfiguration {}
```

`@Configuration` 底层实现就是一个 `@Component`。

### @EnableAutoConfiguration

作用是启用 SpringBoot 的自动配置机制。它的核心是 `@AutoConfigurationPackage` 和 `@Import({AutoConfigurationImportSelector.class})`。

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@AutoConfigurationPackage
@Import({AutoConfigurationImportSelector.class})
public @interface EnableAutoConfiguration {}
```

#### @AutoConfigurationPackage

核心是引入了一个 `@Import(AutoConfigurationPackages.Registrar.class)` 配置类，该类实现了 `ImportBeanDefinitionRegistrar` 接口。这个注解本身的含义就是将主配置类（`@SpringBootApplication` 标注的类）所在的包下面所有的组件都扫描到 Spring 容器中。

```java
static class Registrar implements ImportBeanDefinitionRegistrar, DeterminableImports {
    @Override
    public void registerBeanDefinitions(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
        register(registry, new PackageImports(metadata).getPackageNames().toArray(new String[0]));
    }
    
    @Override
    public Set<Object> determineImports(AnnotationMetadata metadata) {
        return Collections.singleton(new PackageImports(metadata));
    }
}
```

#### AutoConfigurationImportSelector

该类的作用是通过扫描 `spring.factories` 文件，加载所有自动配置类。

```java
protected List<String> getCandidateConfigurations(AnnotationMetadata metadata, AnnotationAttributes attributes) {
    List<String> configurations = SpringFactoriesLoader.loadFactoryNames(getSpringFactoriesLoaderFactoryClass(),
            getBeanClassLoader());
    Assert.notEmpty(configurations, "No auto configuration classes found in META-INF/spring.factories.");
    return configurations;
}
```

### 条件注解过滤

`spring.factories` 包含了很多类，并不是全部都加载。在很多类里面，使用了条件注解如 `@ConditionalOnXXX`，只有当注解上的条件满足才会加载。

```java
@Configuration(proxyBeanMethods = false)
@AutoConfigureAfter(JmxAutoConfiguration.class)
@ConditionalOnProperty(prefix = "spring.application.admin", value = "enabled", havingValue = "true", matchIfMissing = false)
public class SpringApplicationAdminJmxAutoConfiguration {}
```

## 常用条件注解

SpringBoot 提供了一系列条件注解来控制自动配置的加载：

- **@ConditionalOnClass** - 当类路径下存在指定的类时才加载配置
- **@ConditionalOnMissingBean** - 当容器中不存在指定 Bean 时才加载配置
- **@ConditionalOnProperty** - 当配置文件中存在指定属性且值为指定值时才加载配置
- **@ConditionalOnWebApplication** - 仅当是 Web 应用时加载配置
- **@ConditionalOnMissingWebApplication** - 仅当不是 Web 应用时加载配置

## @ComponentScan

让 Spring 自动扫描当前包及其子包下的所有组件，比如标注了 `@Component`、`@Service`、`@Repository` 和 `@Controller` 的类，并把它们注册到 Spring 容器中。

因此，把应用的主类放在根包中，SpringBoot 就会自动扫描并加载所有需要的组件和配置。

## 相关概念

- [[SpringBoot]] - SpringBoot 框架概述
- [[SpringBoot 常用注解]] - SpringBoot 使用的各种注解
- [[SpringBoot 配置管理]] - 配置相关的管理内容
- [[JavaBean 与 SpringBoot Bean 的区别]] - Bean 的注册方式与容器管理差异
