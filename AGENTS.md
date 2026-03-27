# 项目知识库

**生成时间：** 2026-03-26

## 概述

Spring Boot 2.7.18 Hello World REST API。Java 8 + Maven 构建，单一 `/hello` 端点。使用 OpenSpec 进行 spec 驱动的变更管理，使用 Qoder 提供 AI 辅助工作流命令。

## 目录结构

```
./
├── src/main/java/com/example/helloworld/   # 全部 Java 源码（2 个文件）
├── src/main/resources/                      # application.yml（端口配置）
├── openspec/                                # spec 驱动的变更追踪（proposal、design、tasks、specs）
│   ├── config.yaml                          # OpenSpec schema 配置
│   └── changes/<name>/                      # 每个变更的产出物（proposal.md、design.md、tasks.md、specs/）
├── .qoder/                                  # AI 工作流工具
│   ├── commands/opsx/                       # 斜杠命令：propose、apply、archive、explore
│   └── skills/                              # skill：openspec-propose、openspec-apply-change、openspec-explore、openspec-archive-change
├── .opencode/                               # OpenCode 配置
│   └── rules/                               # 项目规则（如中文输出规则）
├── pom.xml                                  # Maven 构建描述文件
├── mvnw                                     # Maven wrapper（锁定 3.9.6）
└── target/                                  # 构建产物（编译后的 class 文件）— 禁止手动编辑
```

## 查找指南

| 任务 | 位置 | 备注 |
|------|------|------|
| 新增/修改端点 | `src/main/java/com/example/helloworld/` | 遵循 `@RestController` + `@GetMapping` 模式 |
| 修改服务器配置 | `src/main/resources/application.yml` | 当前仅有 `server.port: 8080` |
| 提出新变更 | 执行 `/opsx:propose` 或使用 `openspec-propose` skill | 创建 proposal + design + tasks |
| 实施变更 | 执行 `/opsx:apply` 或使用 `openspec-apply-change` skill | 读取 tasks.md，按顺序实施 |
| 探索/思考方案 | 执行 `/opsx:explore` | 只读思考模式，禁止写代码 |
| 归档已完成变更 | 执行 `/opsx:archive` | 移动至 `openspec/changes/archive/` |
| 添加测试 | 创建 `src/test/java/com/example/helloworld/` | 当前无测试；使用 JUnit 5 + MockMvc |

## 约定

- **Java 8 目标** — pom.xml 中 `maven.compiler.source/target` 设为 1.8（设计文档提到 Java 17，但实际不同）
- **Spring Boot 2.7.18** — 非 3.x；设计文档写的是 3.2.x，但 pom.xml 实际用 2.7.18
- **Maven wrapper** — 始终使用 `./mvnw`（锁定 Maven 3.9.6）
- **包结构** — 基础包名 `com.example.helloworld`
- **REST 风格** — `@RestController` 直接返回 `String`（text/plain），非 JSON
- **OpenSpec 工作流** — 变更流程：propose → design → spec → tasks → apply → archive

## 禁止事项

- 禁止编辑 `target/` 下的文件 — 构建产物，编译时自动重新生成
- 禁止在 `/opsx:explore` 模式下写代码 — explore 模式仅用于思考
- 禁止跳过阅读上下文文件（proposal、design、specs）就直接实施 tasks
- 禁止在 explore 模式下自动保存决策 — 只提供建议，不强制保存

## 常用命令

```bash
# 构建
./mvnw clean package

# 运行
./mvnw spring-boot:run
# 或者: java -jar target/helloworld-1.0.0.jar

# 测试（当前无测试）
./mvnw test

# 验证端点
curl http://localhost:8080/hello
# 预期返回: "Hello, World!"
```

## 注意事项

- **未初始化 git 仓库** — 无 `.git`、无 `.gitignore`，`target/` 正常应被 gitignore
- **无 CI/CD** — 无 GitHub Actions、Dockerfile 或部署配置
- **无测试** — pom.xml 声明了 `spring-boot-starter-test` 但 `src/test/` 目录不存在
- **版本不一致** — 设计文档写 Java 17 + Spring Boot 3.2.x，但 pom.xml 实际为 Java 8 + Spring Boot 2.7.18
- **一个活跃变更** — `springboot-helloworld` 位于 openspec/changes/，剩余 1 个待完成任务（3.2: 运行时验证 GET /hello）
