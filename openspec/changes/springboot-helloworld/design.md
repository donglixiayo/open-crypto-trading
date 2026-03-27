## Context

当前项目为空白项目，需要从零搭建一个基于 Spring Boot 的 Web 应用。根据 proposal 中的描述，目标是实现一个 Hello World 服务，作为项目的基础骨架。

## Goals / Non-Goals

**Goals:**
- 搭建标准的 Spring Boot 项目结构（Maven + Java 17）
- 提供一个可运行的 REST API 端点 `/hello`
- 确保项目可以通过 `mvn spring-boot:run` 直接启动

**Non-Goals:**
- 不涉及数据库集成
- 不涉及安全认证
- 不涉及前端页面
- 不涉及 Docker 容器化部署

## Decisions

### 1. 构建工具：Maven

**选择**: Maven  
**理由**: Maven 是 Spring Boot 生态中最广泛使用的构建工具，文档丰富、社区支持好。  
**备选方案**: Gradle — 构建速度更快，但对于简单项目差异不大。

### 2. Java 版本：Java 17

**选择**: Java 17 (LTS)  
**理由**: Java 17 是当前主流的长期支持版本，Spring Boot 3.x 要求最低 Java 17。  
**备选方案**: Java 21 — 更新但生态兼容性稍弱。

### 3. Spring Boot 版本：3.2.x

**选择**: Spring Boot 3.2.x  
**理由**: 当前最新稳定版本，支持 Java 17，包含最新的安全修复。

### 4. 项目包结构

**选择**: `com.example.helloworld` 作为基础包名  
**理由**: 遵循 Java 标准命名约定，简洁明了。

### 5. 返回类型：纯文本

**选择**: 控制器直接返回 `String`，Content-Type 为 `text/plain`  
**理由**: Hello World 场景无需 JSON 封装，保持简单。  
**备选方案**: 返回 JSON 对象 — 对于 Hello World 来说过度设计。

## Risks / Trade-offs

- [风险] 端口 8080 可能被占用 → 可通过 `application.yml` 中的 `server.port` 配置更改
- [风险] Java 17 未安装 → 需要在开发环境中预先安装 JDK 17
