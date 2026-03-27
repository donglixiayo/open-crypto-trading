## 1. 项目初始化

- [x] 1.1 创建 Maven 项目结构（`pom.xml`），配置 Spring Boot 3.2.x 父 POM、Java 17 编译、`spring-boot-starter-web` 和 `spring-boot-starter-test` 依赖
- [x] 1.2 创建标准目录结构 `src/main/java/com/example/helloworld/` 和 `src/main/resources/`

## 2. 核心实现

- [x] 2.1 创建 Spring Boot 主启动类 `HelloWorldApplication.java`（包含 `@SpringBootApplication` 注解和 `main` 方法）
- [x] 2.2 创建 REST 控制器 `HelloController.java`（包含 `@RestController` 注解，提供 `GET /hello` 端点，返回 "Hello, World!"）
- [x] 2.3 创建 `application.yml` 配置文件，设置默认端口 8080

## 3. 验证

- [x] 3.1 执行 `mvn compile` 确保项目编译通过
- [ ] 3.2 启动应用并验证 `GET /hello` 返回 "Hello, World!" 和 HTTP 200
