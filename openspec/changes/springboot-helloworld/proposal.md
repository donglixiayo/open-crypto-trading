## Why

项目需要建立一个基于 Spring Boot 的基础 Web 应用。通过实现一个 Hello World 服务，搭建项目的基础骨架，为后续功能开发奠定基础。

## What Changes

- 使用 Spring Initializr 初始化一个 Spring Boot 项目（Maven 构建，Java 17）
- 引入 `spring-boot-starter-web` 依赖
- 创建一个 REST 控制器，提供 `/hello` GET 端点，返回 "Hello, World!"
- 包含标准的 `application.yml` 配置文件
- 包含 Spring Boot 主启动类

## Capabilities

### New Capabilities
- `hello-api`: 提供一个简单的 HTTP GET 端点 `/hello`，返回 "Hello, World!" 字符串

### Modified Capabilities
<!-- 无已有功能被修改 -->

## Impact

- 新增 Spring Boot 项目结构（`src/main/java`, `src/main/resources`）
- 新增 Maven 构建文件 `pom.xml`
- 新增依赖：`spring-boot-starter-web`, `spring-boot-starter-test`
- 应用默认运行在 `8080` 端口
