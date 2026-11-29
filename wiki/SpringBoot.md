# SpringBoot

SpringBoot 是由 Pivotal 团队提供的全新框架，其设计目的是用来简化 Spring 应用的初始搭建以及开发过程。该框架使用了特定的方式来进行配置，从而使开发人员不再需要定义样板化的配置。SpringBoot 提供了一种新的编程范式，可以更加快速便捷地开发 Spring 项目，在开发过程当中可以专注于应用程序本身的功能开发，而无需在 Spring 配置上花太大的工夫。

## 概述

SpringBoot 基于 Spring4 进行设计，继承了原有 Spring 框架的优秀基因。SpringBoot 准确的说并不是一个框架，而是一些类库的集合。`maven` 或者 `gradle` 项目导入相应依赖即可使用 SpringBoot，而无需自行管理这些类库的版本。

## 主要特点

- **自动配置**：SpringBoot 提供自动配置功能，根据项目的依赖和环境自动设置 Spring 应用程序，减少了手动配置的复杂度。
- **启动器**：SpringBoot 提供"启动器"依赖集合，如 `spring-boot-starter-web`，简化了项目的依赖管理。
- **嵌入式服务器**：SpringBoot 支持嵌入式服务器，如 `Tomcat`、`Jetty` 和 `Undertow`，使得应用程序可以独立运行，无需外部 Web 服务器。
- **生产级别的特性**：SpringBoot 具备生产级别的功能，包括健康检查、应用监控、日志管理等。Actuator 模块可以轻松监控和管理应用程序。
- **无配置的约定**：SpringBoot 遵循"无配置"的原则，使用合理的默认值和约定，减少需要编写的配置代码。
- **快速开发**：SpringBoot 的项目结构和默认配置帮助开发者快速启动新项目。内置工具和插件支持开发、测试和部署。

## 与 Spring 的区别

Spring 提供了大量的子模块，如 Spring Core、Spring Web、Spring Data 等，但它们的配置复杂度较高，且需要开发者手动配置各类文件和依赖。SpringBoot 基于 Spring，目的是简化 Spring 应用的创建和配置。

SpringBoot 是对 Spring 的扩展，简化了 Spring 应用开发的过程，但仍然依赖 Spring 核心库。使用 SpringBoot 开发的应用实际上是基于 Spring 的，只是通过**自动配置**和内置依赖提升了开发效率。

Spring 和 SpringBoot 的主要区别在于配置和启动的复杂性：

1. **配置复杂度**：Spring 框架需要大量的手动配置，包括 XML 配置文件或 Java 配置类，配置过程较为繁琐且易出错。
2. **部署方式**：Spring 应用程序通常需要部署到外部的 Web 服务器，并需要额外的步骤来启动和运行。
3. **自动配置**：SpringBoot 提供了自动配置功能，可以根据项目的依赖自动设置应用程序，极大地简化了配置工作。
4. **嵌入式服务器**：SpringBoot 支持嵌入式服务器，使得应用程序能够独立运行，无需外部 Web 服务器，且可以通过 `java -jar` 命令直接启动。

这些特点使得 SpringBoot 更加适合快速开发和部署应用程序。

## 相关概念

- [[SpringBoot 常用注解]] - SpringBoot 开发中常用的注解
- [[SpringBoot 自动配置]] - SpringBoot 的自动配置机制详解
- [[SpringBoot 配置管理]] - SpringBoot 的配置文件管理和加载优先级
- [[SpringBoot 嵌入式服务器]] - SpringBoot 内置的 Web 服务器
- [[SpringBoot 测试]] - SpringBoot 提供的测试工具和注解
- [[JavaBean 与 SpringBoot Bean 的区别]] - JavaBean 规范与 Spring Bean 的差异

## 来源

- 原文：[[SpringBoot 详解]] (source: https://blog.csdn.net/mldlds/article/details/159168811)
