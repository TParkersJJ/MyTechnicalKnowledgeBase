# SpringBoot 嵌入式服务器

SpringBoot 提供了内置的 Web 服务器，如 `Tomcat`、`Jetty` 和 `Undertow`，嵌入式的服务器功能使得构建和运行 Java Web 应用变得更加简单。

## 嵌入式服务器的优势

1. **简化打包部署**：不需要将应用程序打包为 WAR 包并部署到外部服务器，直接打包为 JAR 文件即可运行。
2. **简化开发和调试**：运行和调试 Web 应用时不需要管理服务器的独立生命周期。
3. **资源占用更少**：内置服务器通常比外部服务器占用的资源少，启动速度更快。

SpringBoot 默认内置 Tomcat 作为嵌入式服务器。如果没有特别修改，应用将使用 Tomcat。

## Maven 依赖

### 默认配置 (Tomcat)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

`spring-boot-starter-web` 默认包含了 `spring-boot-starter-tomcat`。

### 切换到 Jetty

如果要使用 Jetty 代替 Tomcat，需要在 pom.xml 中排除 Tomcat 并添加 Jetty 依赖：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <exclusions>
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-tomcat</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jetty</artifactId>
    </dependency>
</dependencies>
```

### 使用 Undertow

类似地，也可以使用 Undertow：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <exclusions>
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-tomcat</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-undertow</artifactId>
    </dependency>
</dependencies>
```

## 自动配置机制

内置的服务器实际上，SpringBoot 是通过自动配置机制来简化 Web 服务器的配置。应用启动时，SpringBoot 会自动检测类路径中的依赖，并根据它们自动配置 Web 服务器。自动配置类位于 `org.springframework.boot.autoconfigure.web.servlet` 包中，例如 `TomcatServletWebServerFactory`、`JettyServletWebServerFactory` 和 `UndertowServletWebServerFactory`。

```java
@Configuration
@ConditionalOnClass(Servlet.class)
@ConditionalOnMissingBean(ServletWebServerFactory.class)
@EnableConfigurationProperties(WebServerProperties.class)
public class TomcatServletWebServerFactoryConfiguration {
    @Bean
    public TomcatServletWebServerFactory tomcatServletWebServerFactory(WebServerProperties properties) {
        TomcatServletWebServerFactory factory = new TomcatServletWebServerFactory();
        // 配置 Tomcat 服务器
        return factory;
    }
}
```

## ServletWebServerFactory 接口

SpringBoot 使用 `ServletWebServerFactory` 接口及其实现，例如 `TomcatServletWebServerFactory` 来创建内嵌的 Web 服务器。`ServletWebServerFactory` 提供了创建和配置 Web 服务器的能力。当应用启动时，SpringBoot 会创建一个 `ServletWebServerFactory` 实现的实例，并使用该实例启动 Web 服务器。

```java
@Bean
public ServletWebServerFactory servletContainer() {
    TomcatServletWebServerFactory factory = new TomcatServletWebServerFactory();
    factory.setPort(8080);
    return factory;
}
```

## 自定义嵌入式服务器配置

可以通过实现 `TomcatServletWebServerFactory`、`JettyServletWebServerFactory` 或 `UndertowServletWebServerFactory` 接口来自定义嵌入式服务器的配置。

### 自定义 Tomcat 配置示例

```java
@Configuration
public class CustomTomcatFactory extends TomcatServletWebServerFactory {

    @Bean
    @Override
    public ServletWebServerFactory servletContainer() {
        return new TomcatServletWebServerFactory() {
            @Override
            protected Tomcat getTomcatEmbeddedServletContainer() {
                Tomcat tomcat = super.getTomcatEmbeddedServletContainer();
                
                // 自定义 Tomcat 配置
                tomcat.getConnector().setAttribute("maxThreads", 200);
                
                // 可以在这里添加更多自定义逻辑
                return tomcat;
            }
        };
    }
}
```

## 配置方式

也可以通过配置文件来设置嵌入式服务器参数：

**application.properties**:
```properties
server.port=8080
server.servlet.context-path=/myapp
server.tomcat.max-threads=200
server.tomcat.uri-encoding=UTF-8
```

**application.yml**:
```yaml
server:
  port: 8080
  servlet:
    context-path: /myapp
  tomcat:
    max-threads: 200
    uri-encoding: UTF-8
```

## 相关概念

- [[SpringBoot]] - SpringBoot 框架概述
- [[SpringBoot 自动配置]] - 自动配置机制
- [[SpringBoot 配置管理]] - 配置管理相关内容
