# Crypto Trading MVP — Binance 现货网格交易 CLI 工具

## TL;DR

> **Quick Summary**: 基于 Spring Boot 构建一个个人使用的 Binance 现货网格交易 CLI 工具。支持实时行情查看（价格+深度）、市价手动下单、自动网格交易策略，数据持久化到 SQLite。Testnet 优先开发。
> 
> **Deliverables**:
> - Binance API 集成（官方 SDK，现货 REST + WebSocket）
> - 实时行情显示（价格 ticker + 买卖盘深度）
> - 手动市价下单
> - 自动网格交易引擎（算术网格，REST 轮询检测成交）
> - 交易记录 + 网格配置持久化（SQLite）
> - 交互式 CLI 菜单界面
> 
> **Estimated Effort**: Medium-Large
> **Parallel Execution**: YES - 4 waves
> **Critical Path**: T1 → T2 → T5 → T8 → T10 → T12 → T14 → F1-F4

---

## Context

### Original Request
用户要做一个供个人使用的虚拟货币交易工具 MVP，实现行情监控 + 自动交易功能。

### Interview Summary
**Key Discussions**:
- **交易所**: Binance only（不做多交易所抽象）
- **交易类型**: 现货 only（合约移至 v2，减少 50% 复杂度）
- **自动策略**: 仅网格交易（算术网格）
- **Java 版本**: 从 Java 8 升级到 Java 11+（使用币安官方 SDK，减少 ~40% 工作量）
- **安全策略**: Testnet 优先开发，配置切换到主网
- **行情**: 价格 ticker + 买卖盘深度
- **下单**: 仅市价单
- **订单检测**: REST 轮询（每 5 秒）
- **存储**: SQLite + Spring Data JPA
- **CLI**: 交互式菜单（CommandLineRunner + Scanner）
- **密钥**: 环境变量管理

### Research Findings
- **binance-connector-java**: 官方 SDK，支持 REST + WebSocket，需要 Java 11+
- **sqlite-jdbc 3.44.1.0**: 兼容 Java 11
- **当前项目**: 仅 2 个 Java 文件（HelloWorldApplication + HelloController），Spring Boot 2.7.18
- **SQLite 并发**: 需要 WAL 模式 + 连接池限制

### Metis Review
**Identified Gaps** (addressed):
- Java 8 无法使用官方 SDK → 已决定升级到 Java 11
- 合约交易复杂度翻倍 → 已决定 MVP 仅做现货
- 直接主网交易有资金风险 → 已决定 Testnet 优先
- BigDecimal 精度要求 → 已加入 guardrail
- SQLite 并发写入限制 → WAL 模式 + 连接池限制
- AI slop 风险（过度抽象）→ 多项 Must NOT Have guardrail

---

## Work Objectives

### Core Objective
构建一个可以在终端运行的 Binance 现货交易 CLI 工具，支持行情查看、手动下单和自动网格交易，数据存储在本地 SQLite。

### Concrete Deliverables
- `com.example.helloworld.config.*` — Binance 配置 + SQLite 数据源配置
- `com.example.helloworld.binance.*` — Binance API 客户端封装
- `com.example.helloworld.entity.*` — JPA 实体（GridConfig, GridOrder, TradeRecord）
- `com.example.helloworld.repository.*` — Spring Data JPA 仓库
- `com.example.helloworld.trading.*` — 网格交易引擎 + 订单服务
- `com.example.helloworld.cli.*` — 交互式 CLI 菜单
- `pom.xml` — 升级 Java 11 + 新增依赖
- `application.yml` — Binance + SQLite + 网格默认配置

### Definition of Done
- [ ] `./mvnw clean compile` 编译通过
- [ ] `./mvnw spring-boot:run` 启动成功（日志含 "Started HelloWorldApplication"）
- [ ] CLI 菜单可交互（查看价格、查看深度、下市价单、查看余额）
- [ ] 网格交易可启动/停止，在 Testnet 上创建/取消订单
- [ ] 交易记录持久化到 SQLite（data/trading.db 文件存在且有数据）

### Must Have
- 全部使用 `BigDecimal` 处理价格和数量，禁止 `double`/`float`
- Testnet 为默认环境，主网通过配置切换
- 环境变量管理 API 密钥（`BINANCE_API_KEY`, `BINANCE_API_SECRET`）
- SQLite WAL 模式
- 网格交易核心：计算网格价位、批量挂限价单、轮询检测成交、成交后反向挂单
- CLI 菜单循环：主菜单 → 子功能 → 返回主菜单
- 日志中禁止输出 API 密钥

### Must NOT Have (Guardrails)
- ❌ 不做抽象交易所接口（`Exchange`, `SpotExchange` 等）— Binance 专用类即可
- ❌ 不做策略模式抽象（`TradingStrategy` 层级）— 直接写一个 `GridTradingBot`
- ❌ 不做 DTO/VO 爆炸 — Entity 兼做 DTO
- ❌ 不超过 3 个自定义异常类（`BinanceApiException`, `TradingException`, `ConfigException`）
- ❌ 不做自定义日志配置 — 用 Spring Boot 默认 SLF4J
- ❌ 不做 Javadoc（API 客户端公共方法除外）
- ❌ 不做 Web UI / REST 交易端点
- ❌ 不做风控系统
- ❌ 不做合约交易
- ❌ 不做回测
- ❌ 不做单元测试
- ❌ 不做 CI/CD
- ❌ 不做多策略支持
- ❌ 不做多交易所支持
- ❌ 不硬编码 Binance URL — 全部走 application.yml 配置

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — ALL verification is agent-executed. No exceptions.

### Environment Prerequisites (MUST be satisfied before any QA execution)
- **tmux**: 多个 QA 场景使用 `interactive_bash (tmux)` 进行运行时验证和 CLI 交互。如果环境中未安装 tmux，执行者需先安装：`brew install tmux` (macOS) 或 `apt-get install tmux` (Linux)。这是在 Wave 1 的任何 QA 场景执行前的前置步骤。
- **Binance Testnet 账户**: 需要在 https://testnet.binance.vision/ 注册并获取 API Key/Secret。**关键：Testnet 账户通常自带测试余额（BTC + USDT），但执行者需在 QA 开始前确认账户有足够余额**。如余额不足，可通过 Testnet 的 faucet 功能获取测试资产。
- **Testnet 资金要求**:
  - 手动下单 QA（T12）: 至少 0.001 BTC 或等值 USDT
  - 网格交易 QA（T13, T14）: 至少 0.01 BTC + 1000 USDT（用于网格买卖两侧挂单）
  - 如果 Testnet 账户余额不足以执行 QA 场景中的下单操作，QA 预期结果应调整为验证 "余额不足" 的友好错误提示（而非下单成功）
- **Java 11+**: 系统需安装 Java 11 或更高版本，`java -version` 应显示 11+

### Test Decision
- **Infrastructure exists**: NO
- **Automated tests**: None（用户明确排除）
- **Framework**: none

### QA Policy
Every task MUST include agent-executed QA scenarios.
Evidence saved to `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`.

- **Build verification**: `./mvnw clean compile` → exit code 0
- **Runtime verification**: `./mvnw spring-boot:run` → tmux 启动并检查日志（需先安装 tmux）
- **CLI verification**: tmux 交互 → 发送菜单选项 → 验证输出
- **API verification**: 启动应用后检查日志中的 Testnet 连接信息
- **DB verification**: `ls -la data/trading.db` → 文件存在

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Foundation — start immediately):
├── Task 1: Git init + .gitignore [quick]
├── Task 2: pom.xml 升级 Java 11 + 新增依赖 [quick]
├── Task 3: application.yml Binance + SQLite 配置 [quick]
└── Task 4: SQLite 数据源 + Hibernate 方言配置 [quick]

Wave 2 (Core Infrastructure — after Wave 1):
├── Task 5: Binance API 客户端封装 (depends: 2, 3) [unspecified-high]
├── Task 6: JPA 实体定义 (depends: 4) [quick]
├── Task 7: Spring Data JPA Repository (depends: 6) [quick]
└── Task 8: WebSocket 行情流 (depends: 2, 3, 5) [unspecified-high]

Wave 3 (Business Logic + CLI — after Wave 2):
├── Task 9: OrderService 订单服务 (depends: 5, 7) [unspecified-high]
├── Task 10: GridTradingBot 网格引擎 (depends: 5, 7, 8) [deep]
├── Task 11: CLI 菜单骨架 + 行情显示 (depends: 5, 8) [unspecified-high]
└── Task 12: CLI 手动下单 + 账户查看 (depends: 9, 11) [unspecified-high]

Wave 4 (Integration — after Wave 3):
├── Task 13: CLI 网格交易管理 (depends: 10, 11) [unspecified-high]
└── Task 14: 端到端集成 + 清理 (depends: 12, 13) [deep]

Wave FINAL (Verification — after ALL tasks):
├── Task F1: Plan compliance audit (oracle)
├── Task F2: Code quality review (unspecified-high)
├── Task F3: Real manual QA (unspecified-high)
└── Task F4: Scope fidelity check (deep)
-> Present results -> Get explicit user okay
```

### Dependency Matrix

| Task | Depends On | Blocks | Wave |
|------|-----------|--------|------|
| T1   | —         | T2     | 1    |
| T2   | T1        | T5, T8 | 1    |
| T3   | —         | T5, T8 | 1    |
| T4   | —         | T6     | 1    |
| T5   | T2, T3    | T9, T10, T11 | 2 |
| T6   | T4        | T7     | 2    |
| T7   | T6        | T9, T10 | 2   |
| T8   | T2, T3, **T5** | T10, T11 | 2  |
| T9   | T5, T7    | T12    | 3    |
| T10  | T5, T7, T8 | T13   | 3    |
| T11  | T5, T8    | T12, T13 | 3  |
| T12  | T9, T11   | T14    | 3    |
| T13  | T10, T11  | T14    | 4    |
| T14  | T12, T13  | F1-F4  | 4    |

### Agent Dispatch Summary

- **Wave 1**: **4 tasks** — T1 → `quick`, T2 → `quick`, T3 → `quick`, T4 → `quick`
- **Wave 2**: **4 tasks** — T5 → `unspecified-high`, T6 → `quick`, T7 → `quick`, T8 → `unspecified-high`
- **Wave 3**: **4 tasks** — T9 → `unspecified-high`, T10 → `deep`, T11 → `unspecified-high`, T12 → `unspecified-high`
- **Wave 4**: **2 tasks** — T13 → `unspecified-high`, T14 → `deep`
- **FINAL**: **4 tasks** — F1 → `oracle`, F2 → `unspecified-high`, F3 → `unspecified-high`, F4 → `deep`

---

## TODOs

### Wave 1: Foundation

- [x] 1. Git 初始化 + .gitignore + 关联远程仓库

  **What to do**:
  - 在项目根目录执行 `git init`
  - 创建 `.gitignore` 文件，包含：`target/`, `*.db`, `.env`, `.DS_Store`, `*.iml`, `.idea/`, `*.class`, `data/`
  - 执行首次提交
  - 关联远程仓库：`git remote add origin https://github.com/donglixiayo/open-crypto-trading`
  - 推送到远程：`git push -u origin main`（如果默认分支为 master，先 `git branch -M main`）

  **Must NOT do**:
  - 不要配置 git hooks
  - 不要创建 README.md
  - 不要使用 `--force` push

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: [`git-master`]
    - `git-master`: Git 初始化、远程关联和首次推送是核心 git 操作

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2, 3, 4)
  - **Blocks**: Task 2
  - **Blocked By**: None

  **References**:
  **Pattern References**:
  - 无（新建文件）

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: Git 仓库初始化并关联远程成功
    Tool: Bash
    Preconditions: 项目根目录无 .git 文件夹
    Steps:
      1. 执行 `git rev-parse --is-inside-work-tree` → 输出 "true"
      2. 执行 `git log --oneline -1` → 显示首次提交信息
      3. 执行 `cat .gitignore` → 包含 "target/" 和 "*.db"
      4. 执行 `git remote -v` → 显示 origin 指向 https://github.com/donglixiayo/open-crypto-trading
      5. 执行 `git status` → 显示 "Your branch is up to date with 'origin/main'"
    Expected Result: git 仓库存在，.gitignore 内容正确，远程已关联且首次推送成功
    Failure Indicators: git rev-parse 返回错误，remote 未关联，push 失败
    Evidence: .sisyphus/evidence/task-1-git-init.txt

  Scenario: .gitignore 正确排除构建产物
    Tool: Bash
    Preconditions: git 仓库已初始化
    Steps:
      1. 执行 `git status` → 不应显示 target/ 目录下的任何文件
      2. 执行 `git check-ignore target/classes` → 输出 "target/classes"
    Expected Result: target/ 被正确忽略
    Failure Indicators: target/ 下文件出现在 git status 中
    Evidence: .sisyphus/evidence/task-1-gitignore-verify.txt
  ```

  **Commit**: YES
  - Message: `chore: init git repo with .gitignore`
  - Files: `.gitignore`
  - Pre-commit: —
  - Post-commit: `git push -u origin main`

- [ ] 2. pom.xml 升级 Java 11 + 新增依赖

  **What to do**:
  - 修改 `pom.xml` 中 `maven.compiler.source` 和 `maven.compiler.target` 从 `1.8` 改为 `11`
  - 添加以下依赖：
    - `io.github.binance:binance-connector-java` (最新稳定版) — Binance 官方 SDK
    - `org.springframework.boot:spring-boot-starter-data-jpa` — JPA 支持
    - `org.xerial:sqlite-jdbc:3.44.1.0` — SQLite JDBC 驱动
    - `com.github.gwenn:sqlite-dialect:0.1.2` — Hibernate SQLite 方言（通过 jitpack.io）
  - 添加 jitpack.io repository（sqlite-dialect 需要）
  - 移除 `spring-boot-starter-test` 依赖（MVP 不写测试）
  - 运行 `./mvnw clean compile` 确认编译通过

  **Must NOT do**:
  - 不要升级 Spring Boot 版本（保持 2.7.18）
  - 不要添加 Lombok 或其他非必要依赖
  - 不要添加测试框架

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (depends on T1 for git)
  - **Parallel Group**: Wave 1 (sequential after T1, parallel with T3, T4)
  - **Blocks**: Tasks 5, 8
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `pom.xml` — 当前 Maven 配置，需要修改 Java 版本和添加依赖

  **External References**:
  - binance-connector-java GitHub: `https://github.com/binance/binance-connector-java` — 官方 SDK 仓库，查看最新版本号和 Maven 坐标
  - sqlite-dialect: `https://github.com/nickygerritsen/sqlite-dialect` 或 `https://github.com/gwenn/sqlite-dialect` — SQLite Hibernate 方言

  **WHY Each Reference Matters**:
  - `pom.xml`: 需要找到 `maven.compiler.source/target` 位置进行修改，并在 `<dependencies>` 块内添加新依赖
  - 官方 SDK repo: 获取最新版本号和正确的 groupId/artifactId

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 编译通过且依赖全部下载
    Tool: Bash
    Preconditions: pom.xml 已修改
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 执行 `./mvnw dependency:tree | grep binance` → 显示 binance-connector-java 依赖
      3. 执行 `./mvnw dependency:tree | grep sqlite` → 显示 sqlite-jdbc 依赖
    Expected Result: BUILD SUCCESS，所有新依赖存在于依赖树中
    Failure Indicators: 编译错误、依赖下载失败
    Evidence: .sisyphus/evidence/task-2-compile.txt

  Scenario: Java 版本确认为 11
    Tool: Bash
    Preconditions: pom.xml 已修改
    Steps:
      1. 执行 `grep -A1 'maven.compiler.source' pom.xml` → 包含 "11"
      2. 执行 `grep -A1 'maven.compiler.target' pom.xml` → 包含 "11"
    Expected Result: Java 编译目标为 11
    Failure Indicators: 仍然是 1.8
    Evidence: .sisyphus/evidence/task-2-java-version.txt
  ```

  **Commit**: YES (groups with T3, T4)
  - Message: `chore: upgrade to Java 11, add Binance SDK + SQLite deps and config`
  - Files: `pom.xml`
  - Pre-commit: `./mvnw clean compile`

- [ ] 3. application.yml 完整配置

  **What to do**:
  - 扩展 `src/main/resources/application.yml`，添加：
    - Binance 配置块：`binance.api.baseUrl` (testnet: `https://testnet.binance.vision`)、`binance.api.wsUrl` (testnet: `wss://testnet.binance.vision/ws`)、`binance.api.key` (`${BINANCE_API_KEY:}`)、`binance.api.secret` (`${BINANCE_API_SECRET:}`)
    - SQLite 数据源配置：`spring.datasource.url: jdbc:sqlite:data/trading.db`、`spring.datasource.driver-class-name: org.sqlite.JDBC`、`spring.jpa.database-platform: org.sqlite.hibernate.dialect.SQLiteDialect`（或 gwenn dialect 全限定名）、`spring.jpa.hibernate.ddl-auto: update`
    - SQLite 连接池：`spring.datasource.hikari.maximum-pool-size: 5`、`spring.datasource.hikari.connection-init-sql: PRAGMA journal_mode=WAL; PRAGMA busy_timeout=5000;`
    - 网格默认配置：`grid.default.pollingIntervalMs: 5000`
    - 日志级别：`logging.level.com.example.helloworld: INFO`
  - 保留现有的 `server.port: 8080`

  **Must NOT do**:
  - 不要硬编码 API 密钥
  - 不要添加主网 URL（Testnet 为默认）
  - 不要添加 Logback XML 配置文件

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 4)
  - **Blocks**: Tasks 5, 8
  - **Blocked By**: None

  **References**:
  **Pattern References**:
  - `src/main/resources/application.yml` — 当前配置仅 `server.port: 8080`，需要扩展

  **External References**:
  - Binance Testnet: `https://testnet.binance.vision` — Spot testnet base URL
  - Spring Data JPA + SQLite 配置参考: `https://github.com/nickygerritsen/sqlite-dialect`

  **WHY Each Reference Matters**:
  - `application.yml`: 需要保留现有配置并在其基础上扩展
  - Testnet URL: 确保默认连接 testnet 而非主网

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 配置文件格式正确且包含所有必需项
    Tool: Bash
    Preconditions: application.yml 已修改
    Steps:
      1. 执行 `cat src/main/resources/application.yml` → 包含 "testnet.binance.vision"
      2. 验证包含 "BINANCE_API_KEY" 环境变量引用
      3. 验证包含 "jdbc:sqlite:data/trading.db"
      4. 验证包含 "journal_mode=WAL"
      5. 验证包含 "server.port: 8080"（保留原有配置）
    Expected Result: 所有配置项存在且格式正确
    Failure Indicators: 缺少配置项、YAML 格式错误
    Evidence: .sisyphus/evidence/task-3-config.txt

  Scenario: 不含硬编码密钥
    Tool: Bash (grep)
    Preconditions: application.yml 已修改
    Steps:
      1. 使用 grep 搜索 application.yml 中不应包含真实 API key 字符串（长度 > 20 的随机字符串）
      2. 验证 key 和 secret 字段引用的是 ${BINANCE_API_KEY:} 和 ${BINANCE_API_SECRET:} 环境变量
    Expected Result: 无硬编码密钥，仅有环境变量占位符
    Failure Indicators: 发现硬编码的密钥字符串
    Evidence: .sisyphus/evidence/task-3-no-hardcoded-keys.txt
  ```

  **Commit**: YES (groups with T2, T4)
  - Message: `chore: upgrade to Java 11, add Binance SDK + SQLite deps and config`
  - Files: `src/main/resources/application.yml`
  - Pre-commit: —

- [ ] 4. SQLite 数据源 + Hibernate 方言配置类

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/config/DataSourceConfig.java`:
    - `@Configuration` 类
    - 确保 `data/` 目录在应用启动时自动创建（`@PostConstruct` 创建目录）
  - 如果 gwenn/sqlite-dialect 不提供开箱即用的方言类，创建 `SQLiteDialect.java` 继承 Hibernate `Dialect`，注册基本 SQL 类型映射
  - 确保 `./mvnw clean compile` 通过

  **Must NOT do**:
  - 不要创建复杂的数据库迁移框架（不用 Flyway/Liquibase）
  - 不要创建多数据源配置

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 3)
  - **Blocks**: Task 6
  - **Blocked By**: None

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/HelloWorldApplication.java` — Spring Boot 主类，参考包结构

  **External References**:
  - gwenn sqlite-dialect: `https://github.com/gwenn/sqlite-dialect` — 查看是否提供开箱即用的 Dialect 类名
  - Spring Boot 2.7.x Data JPA 自动配置: Spring 官方文档

  **WHY Each Reference Matters**:
  - `HelloWorldApplication.java`: 确认包名 `com.example.helloworld`，新配置类放在 `com.example.helloworld.config`
  - sqlite-dialect: 决定是否需要自定义 Dialect 类

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 配置类编译通过
    Tool: Bash
    Preconditions: 配置类已创建
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 验证 `target/classes/com/example/helloworld/config/DataSourceConfig.class` 存在
    Expected Result: 编译成功，class 文件生成
    Failure Indicators: 编译错误
    Evidence: .sisyphus/evidence/task-4-compile.txt

  Scenario: 应用启动时创建 data 目录和 SQLite 数据库
    Tool: interactive_bash (tmux)
    Preconditions: data/ 目录不存在
    Steps:
      1. 删除 data/ 目录（如存在）
      2. 在 tmux 中执行 `./mvnw spring-boot:run`
      3. 等待日志出现 "Started HelloWorldApplication"（timeout: 60s）
      4. 执行 `ls -la data/` → 目录存在
      5. 执行 `ls -la data/trading.db` → 文件存在
      6. Ctrl+C 停止应用
    Expected Result: data/ 目录和 trading.db 文件自动创建
    Failure Indicators: 启动失败、目录/文件不存在
    Evidence: .sisyphus/evidence/task-4-db-creation.txt
  ```

  **Commit**: YES (groups with T2, T3)
  - Message: `chore: upgrade to Java 11, add Binance SDK + SQLite deps and config`
  - Files: `src/main/java/com/example/helloworld/config/DataSourceConfig.java`, `SQLiteDialect.java` (if needed)
  - Pre-commit: `./mvnw clean compile`

### Wave 2: Core Infrastructure

- [ ] 5. Binance REST API 客户端封装

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/config/BinanceConfig.java`:
    - `@Configuration` + `@ConfigurationProperties(prefix = "binance.api")`
    - 字段：`baseUrl`, `wsUrl`, `key`, `secret`
  - 创建 `src/main/java/com/example/helloworld/binance/BinanceApiClient.java`:
    - `@Service`，注入 `BinanceConfig`
    - 使用 binance-connector-java 官方 SDK 的 `SpotClient` 封装以下方法：
      - `getTicker(String symbol)` → 返回当前价格（BigDecimal）
      - `getOrderBook(String symbol, int limit)` → 返回买卖盘深度
      - `getAccountInfo()` → 返回账户余额
      - `placeMarketOrder(String symbol, String side, BigDecimal quantity)` → 市价单
      - `placeLimitOrder(String symbol, String side, BigDecimal price, BigDecimal quantity)` → 限价单（网格用）
      - `cancelOrder(String symbol, long orderId)` → 取消订单
      - `getOpenOrders(String symbol)` → 查询当前挂单
      - `getOrder(String symbol, long orderId)` → 查询单个订单状态
    - 所有价格/数量参数使用 `BigDecimal`
    - API 响应解析为简单 POJO（在 `binance/model/` 下）
  - 创建 `src/main/java/com/example/helloworld/binance/model/` 下的模型类：
    - `TickerPrice.java` — 字段：`symbol` (String), `price` (BigDecimal)
    - `OrderBookEntry.java` — 字段：`price` (BigDecimal), `quantity` (BigDecimal)
    - `OrderResult.java` — 字段：`orderId` (long), `symbol` (String), `side` (String), `status` (String), `price` (BigDecimal), `executedQty` (BigDecimal)
    - `AccountBalance.java` — 字段：`asset` (String), `free` (BigDecimal), `locked` (BigDecimal)
  - 创建 `src/main/java/com/example/helloworld/binance/BinanceApiException.java` — 自定义异常包装 SDK 异常
  - 日志中不输出 API 密钥

  **Must NOT do**:
  - 不要创建抽象 Exchange 接口
  - 不要在模型类上添加 Lombok
  - 不要创建多余的 DTO/VO 转换层
  - 不要添加合约（Futures）相关方法
  - 不要添加 Javadoc（公共方法签名除外）

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: []
  - Reason: 核心 API 客户端，涉及 SDK 集成、JSON 解析、错误处理，中等复杂度

  **Parallelization**:
  - **Can Run In Parallel**: YES (with T6, T7, T8)
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 9, 10, 11
  - **Blocked By**: Tasks 2, 3

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/HelloWorldApplication.java` — 包结构参考
  - `src/main/resources/application.yml` — Binance 配置项名称（binance.api.*）

  **External References**:
  - binance-connector-java GitHub: `https://github.com/binance/binance-connector-java` — SpotClient 用法、API 方法签名
  - Binance Spot API 文档: `https://binance-docs.github.io/apidocs/spot/en/` — REST 端点参考

  **WHY Each Reference Matters**:
  - binance-connector-java: 需要了解 `SpotClient` 的创建方式、方法命名、参数格式
  - Binance API 文档: 需要了解各端点的请求/响应格式，特别是 testnet 的差异

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: API 客户端编译通过
    Tool: Bash
    Preconditions: 所有 binance 包文件已创建
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 验证 `target/classes/com/example/helloworld/binance/BinanceApiClient.class` 存在
      3. 验证 `target/classes/com/example/helloworld/binance/model/TickerPrice.class` 存在
    Expected Result: 编译成功
    Failure Indicators: 编译错误、缺少 class 文件
    Evidence: .sisyphus/evidence/task-5-compile.txt

  Scenario: Testnet 连接验证（获取 BTC/USDT 价格）
    Tool: interactive_bash (tmux)
    Preconditions: BINANCE_API_KEY 和 BINANCE_API_SECRET 环境变量设置为 testnet 密钥
    Steps:
      1. 在 tmux 中执行 `BINANCE_API_KEY=testkey BINANCE_API_SECRET=testsecret ./mvnw spring-boot:run`
      2. 等待日志出现 "Started HelloWorldApplication"（timeout: 60s）
      3. 检查应用日志中无 API 密钥泄露（grep 日志无 "testkey" 或 "testsecret"）
      4. Ctrl+C 停止应用
    Expected Result: 应用启动成功，无密钥泄露
    Failure Indicators: 启动失败、日志中出现密钥
    Evidence: .sisyphus/evidence/task-5-testnet-connect.txt
  ```

  **Commit**: YES
  - Message: `feat(binance): add Binance REST API client wrapper`
  - Files: `binance/` package
  - Pre-commit: `./mvnw clean compile`

- [ ] 6. JPA 实体定义

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/entity/GridConfig.java`:
    - `@Entity`, `@Table(name = "grid_config")`
    - 字段（全部 BigDecimal 处理金额）：`id` (Long, @GeneratedValue), `symbol` (String), `lowerPrice` (BigDecimal), `upperPrice` (BigDecimal), `gridCount` (int), `quantityPerGrid` (BigDecimal), `investmentAmount` (BigDecimal), `status` (String: "RUNNING"/"STOPPED"/"COMPLETED"), `createdAt` (LocalDateTime), `updatedAt` (LocalDateTime)
  - 创建 `src/main/java/com/example/helloworld/entity/GridOrder.java`:
    - `@Entity`, `@Table(name = "grid_order")`
    - 字段：`id` (Long), `gridConfigId` (Long), `binanceOrderId` (Long), `symbol` (String), `side` (String: "BUY"/"SELL"), `price` (BigDecimal), `quantity` (BigDecimal), `status` (String: "PENDING"/"FILLED"/"CANCELLED"), `gridLevel` (int), `createdAt` (LocalDateTime), `filledAt` (LocalDateTime nullable)
  - 创建 `src/main/java/com/example/helloworld/entity/TradeRecord.java`:
    - `@Entity`, `@Table(name = "trade_record")`
    - 字段：`id` (Long), `gridConfigId` (Long nullable), `binanceOrderId` (Long), `symbol` (String), `side` (String), `price` (BigDecimal), `quantity` (BigDecimal), `total` (BigDecimal), `isManual` (boolean), `createdAt` (LocalDateTime)
  - 所有 BigDecimal 字段使用 `@Column(precision = 20, scale = 8)`

  **Must NOT do**:
  - 不要使用 Lombok（手写 getter/setter/toString）
  - 不要创建 DTO/VO — Entity 直接用
  - 不要添加复杂的关联映射（`@OneToMany` 等）— 用 `gridConfigId` 字段代替
  - 不要创建 Auditing 配置

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with T5, T8)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 7
  - **Blocked By**: Task 4

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/config/DataSourceConfig.java` — 确认 SQLite 方言配置，影响 JPA DDL 生成

  **External References**:
  - Spring Data JPA Entity 注解: 标准 JPA 2.x 注解
  - SQLite 支持的类型: INTEGER, REAL, TEXT, BLOB — BigDecimal 映射为 NUMERIC

  **WHY Each Reference Matters**:
  - DataSourceConfig: 确认 Hibernate 方言支持 BigDecimal 的 precision/scale 映射
  - SQLite 类型: 确保 BigDecimal 的 `@Column(precision, scale)` 在 SQLite 上正确工作

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 实体类编译通过
    Tool: Bash
    Preconditions: 实体类已创建
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 验证 `target/classes/com/example/helloworld/entity/GridConfig.class` 存在
      3. 验证 `target/classes/com/example/helloworld/entity/GridOrder.class` 存在
      4. 验证 `target/classes/com/example/helloworld/entity/TradeRecord.class` 存在
    Expected Result: 3 个实体类编译成功
    Failure Indicators: 编译错误
    Evidence: .sisyphus/evidence/task-6-compile.txt

  Scenario: Hibernate 自动建表
    Tool: interactive_bash (tmux)
    Preconditions: data/ 目录已清空
    Steps:
      1. 删除 data/trading.db（如存在）
      2. 在 tmux 中执行 `./mvnw spring-boot:run`
      3. 等待日志出现 "Started HelloWorldApplication"
      4. 执行 `sqlite3 data/trading.db ".tables"` → 显示 grid_config, grid_order, trade_record
      5. 执行 `sqlite3 data/trading.db ".schema grid_config"` → 显示包含 lower_price, upper_price 等列
      6. Ctrl+C 停止应用
    Expected Result: 3 张表自动创建，列名和类型正确
    Failure Indicators: 表不存在、列缺失
    Evidence: .sisyphus/evidence/task-6-tables.txt
  ```

  **Commit**: YES (groups with T7)
  - Message: `feat(data): add JPA entities and repositories for trading data`
  - Files: `entity/` package
  - Pre-commit: `./mvnw clean compile`

- [ ] 7. Spring Data JPA Repository

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/repository/GridConfigRepository.java`:
    - `extends JpaRepository<GridConfig, Long>`
    - 方法：`List<GridConfig> findByStatus(String status)`, `Optional<GridConfig> findBySymbolAndStatus(String symbol, String status)`
  - 创建 `src/main/java/com/example/helloworld/repository/GridOrderRepository.java`:
    - `extends JpaRepository<GridOrder, Long>`
    - 方法：`List<GridOrder> findByGridConfigIdAndStatus(Long gridConfigId, String status)`, `Optional<GridOrder> findByBinanceOrderId(Long binanceOrderId)`, `List<GridOrder> findByGridConfigId(Long gridConfigId)`
  - 创建 `src/main/java/com/example/helloworld/repository/TradeRecordRepository.java`:
    - `extends JpaRepository<TradeRecord, Long>`
    - 方法：`List<TradeRecord> findBySymbolOrderByCreatedAtDesc(String symbol)`, `List<TradeRecord> findByGridConfigId(Long gridConfigId)`

  **Must NOT do**:
  - 不要创建 Service 层的 CRUD 包装
  - 不要添加自定义 @Query
  - 不要添加分页支持

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (depends on T6)
  - **Parallel Group**: Wave 2 (after T6)
  - **Blocks**: Tasks 9, 10
  - **Blocked By**: Task 6

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/entity/GridConfig.java` — 实体类字段名，Repository 方法名需与字段名匹配
  - `src/main/java/com/example/helloworld/entity/GridOrder.java` — 同上
  - `src/main/java/com/example/helloworld/entity/TradeRecord.java` — 同上

  **WHY Each Reference Matters**:
  - Entity 类: Spring Data JPA 方法名推导依赖实体字段名，必须一一对应

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: Repository 编译通过
    Tool: Bash
    Preconditions: Repository 接口已创建
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 验证 `target/classes/com/example/helloworld/repository/GridConfigRepository.class` 存在
    Expected Result: 编译成功
    Failure Indicators: 编译错误（常见：方法名拼写错误导致 Spring Data 方法推导失败）
    Evidence: .sisyphus/evidence/task-7-compile.txt

  Scenario: 应用启动无 Repository bean 创建错误
    Tool: interactive_bash (tmux)
    Preconditions: 实体和 Repository 都已就绪
    Steps:
      1. 在 tmux 中执行 `./mvnw spring-boot:run`
      2. 等待日志出现 "Started HelloWorldApplication"（timeout: 60s）
      3. 检查日志中无 "Error creating bean" 或 "BeanCreationException"
      4. Ctrl+C 停止应用
    Expected Result: 应用启动成功，Repository bean 正常注入
    Failure Indicators: BeanCreationException、方法名推导失败
    Evidence: .sisyphus/evidence/task-7-startup.txt
  ```

  **Commit**: YES (groups with T6)
  - Message: `feat(data): add JPA entities and repositories for trading data`
  - Files: `repository/` package
  - Pre-commit: `./mvnw clean compile`

- [ ] 8. WebSocket 行情流客户端

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/binance/BinanceWebSocketClient.java`:
    - `@Service`，注入 `BinanceConfig`
    - 使用 binance-connector-java SDK 的 WebSocket API 订阅：
      - `miniTickerStream(symbol)` — 实时价格推送
      - `partialDepthStream(symbol, levels, speed)` — 买卖盘深度推送（5 档）
    - 提供回调机制：内部维护最新的 `TickerPrice` 和 `List<OrderBookEntry>` (bids/asks)
    - 线程安全：使用 `volatile` 或 `AtomicReference` 存储最新数据
    - 自动重连：SDK 内置或手动实现指数退避重连
    - 提供方法：
      - `startStreaming(String symbol)` — 启动 WebSocket 连接
      - `stopStreaming()` — 关闭连接
      - `getLatestPrice()` → BigDecimal
      - `getLatestBids()` → List<OrderBookEntry>
      - `getLatestAsks()` → List<OrderBookEntry>
      - `isConnected()` → boolean

  **Must NOT do**:
  - 不要订阅 K 线或成交流（MVP 不需要）
  - 不要做复杂的事件总线/观察者模式
  - 不要添加合约 WebSocket 流

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: []
  - Reason: WebSocket 集成涉及并发、重连、线程安全，中等复杂度

  **Parallelization**:
  - **Can Run In Parallel**: NO (depends on T5 for shared model classes and BinanceConfig)
  - **Parallel Group**: Wave 2 (after T5 completes; parallel with T6, T7)
  - **Blocks**: Tasks 10, 11
  - **Blocked By**: Tasks 2, 3, **5** (BinanceConfig.java, TickerPrice.java, OrderBookEntry.java are created by Task 5)

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/config/BinanceConfig.java` — WebSocket URL 配置项（由 Task 5 创建）
  - `src/main/java/com/example/helloworld/binance/model/TickerPrice.java` — 复用行情模型类（由 Task 5 创建）
  - `src/main/java/com/example/helloworld/binance/model/OrderBookEntry.java` — 复用深度模型类（由 Task 5 创建）

  **External References**:
  - binance-connector-java WebSocket 用法: `https://github.com/binance/binance-connector-java` — README 中 WebSocket 示例
  - Binance WebSocket Streams: `https://binance-docs.github.io/apidocs/spot/en/#websocket-market-streams` — 流名称和数据格式

  **WHY Each Reference Matters**:
  - SDK WebSocket 示例: 需要了解 SDK 的 WebSocket 回调 API 和订阅方式
  - Binance 文档: 确认 miniTicker 和 depth 流的 JSON 格式，用于解析
  - Task 5 创建的文件: BinanceConfig 提供 wsUrl 配置，TickerPrice/OrderBookEntry 作为共享数据模型

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: WebSocket 客户端编译通过
    Tool: Bash
    Preconditions: WebSocket 客户端代码已创建
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 验证 `target/classes/com/example/helloworld/binance/BinanceWebSocketClient.class` 存在
    Expected Result: 编译成功
    Failure Indicators: 编译错误
    Evidence: .sisyphus/evidence/task-8-compile.txt

  Scenario: WebSocket 连接 Testnet（如果 testnet 支持 WebSocket）
    Tool: interactive_bash (tmux)
    Preconditions: 应用可启动
    Steps:
      1. 在 tmux 中启动应用
      2. 检查日志中是否有 WebSocket 连接相关信息
      3. 如果 testnet 不支持 WebSocket（可能），记录此情况并验证代码逻辑正确
      4. Ctrl+C 停止应用
    Expected Result: WebSocket 代码编译通过，连接逻辑合理
    Failure Indicators: 编译错误、运行时 NPE
    Evidence: .sisyphus/evidence/task-8-websocket.txt
  ```

  **Commit**: YES
  - Message: `feat(binance): add WebSocket market data streaming`
  - Files: `binance/BinanceWebSocketClient.java`
  - Pre-commit: `./mvnw clean compile`

### Wave 3: Business Logic + CLI

- [ ] 9. OrderService 订单服务

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/trading/OrderService.java`:
    - `@Service`，注入 `BinanceApiClient`, `TradeRecordRepository`, `GridOrderRepository`
    - 方法：
      - `placeMarketBuy(String symbol, BigDecimal quantity)` → 下市价买单，记录到 trade_record（isManual=true）
      - `placeMarketSell(String symbol, BigDecimal quantity)` → 下市价卖单，记录到 trade_record
      - `placeLimitOrder(String symbol, String side, BigDecimal price, BigDecimal quantity, Long gridConfigId, int gridLevel)` → 下限价单（网格用），记录到 grid_order
      - `cancelOrder(String symbol, long orderId)` → 取消订单，更新 grid_order 状态
      - `syncOrderStatus(String symbol, long orderId)` → 查询订单最新状态，更新 grid_order/trade_record
      - `getOpenOrders(String symbol)` → 查询当前挂单
    - 每次下单都持久化到数据库
    - 使用 try-catch 包装 BinanceApiException，抛出 TradingException
  - 创建 `src/main/java/com/example/helloworld/trading/TradingException.java`:
    - 继承 `RuntimeException`，包含 message 和 cause

  **Must NOT do**:
  - 不要添加风控检查（最大金额、频率限制等）
  - 不要添加重试逻辑
  - 不要创建 OrderFactory 或 Builder 模式

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: []
  - Reason: 连接 API 客户端和数据层，需要事务处理和错误处理

  **Parallelization**:
  - **Can Run In Parallel**: YES (with T10, T11)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 12
  - **Blocked By**: Tasks 5, 7

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/binance/BinanceApiClient.java` — API 方法签名，调用方式
  - `src/main/java/com/example/helloworld/repository/TradeRecordRepository.java` — 保存交易记录
  - `src/main/java/com/example/helloworld/repository/GridOrderRepository.java` — 保存网格订单
  - `src/main/java/com/example/helloworld/entity/TradeRecord.java` — 实体字段，构造方式
  - `src/main/java/com/example/helloworld/entity/GridOrder.java` — 实体字段，状态枚举

  **WHY Each Reference Matters**:
  - BinanceApiClient: 需要知道每个 API 方法的返回类型和异常类型
  - Entity 类: 需要知道字段名和类型来正确构造和保存实体
  - Repository: 需要知道可用的查询方法

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: OrderService 编译通过
    Tool: Bash
    Preconditions: OrderService 和 TradingException 已创建
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 验证 `target/classes/com/example/helloworld/trading/OrderService.class` 存在
      3. 验证 `target/classes/com/example/helloworld/trading/TradingException.class` 存在
    Expected Result: 编译成功
    Failure Indicators: 编译错误
    Evidence: .sisyphus/evidence/task-9-compile.txt

  Scenario: 应用启动无 Service bean 错误
    Tool: interactive_bash (tmux)
    Preconditions: 所有依赖 bean 已就绪
    Steps:
      1. 在 tmux 中执行 `./mvnw spring-boot:run`
      2. 等待日志出现 "Started HelloWorldApplication"（timeout: 60s）
      3. 检查日志无 "Error creating bean" 相关错误
      4. Ctrl+C 停止应用
    Expected Result: OrderService bean 注入成功
    Failure Indicators: BeanCreationException
    Evidence: .sisyphus/evidence/task-9-startup.txt
  ```

  **Commit**: YES
  - Message: `feat(trading): add order service for spot trading`
  - Files: `trading/OrderService.java`, `trading/TradingException.java`
  - Pre-commit: `./mvnw clean compile`

- [ ] 10. GridTradingBot 网格交易引擎

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/trading/GridTradingBot.java`:
    - `@Service`，注入 `BinanceApiClient`, `BinanceWebSocketClient`, `OrderService`, `GridConfigRepository`, `GridOrderRepository`
    - 核心功能：
      1. **计算网格价位**: `calculateGridLevels(BigDecimal lowerPrice, BigDecimal upperPrice, int gridCount)` → 等差计算每个网格价位（List<BigDecimal>）
      2. **启动网格**: `startGrid(GridConfig config)`:
         - 获取当前价格
         - 计算网格价位
         - 在当前价格以下的每个网格价位放买单
         - 在当前价格以上的每个网格价位放卖单
         - 保存 GridConfig 到数据库（status=RUNNING）
         - 保存所有 GridOrder 到数据库
      3. **监控循环**: `startMonitoring()`:
         - 使用 `ScheduledExecutorService` 每 5 秒执行一次
         - 遍历所有 PENDING 状态的 GridOrder
         - 调用 `BinanceApiClient.getOrder()` 检查是否成交
         - 如果成交：更新 GridOrder 状态为 FILLED，记录 TradeRecord，在相邻网格价位挂反向单
      4. **停止网格**: `stopGrid(Long gridConfigId)`:
         - 取消所有 PENDING 状态的 GridOrder
         - 更新 GridConfig 状态为 STOPPED
         - 停止监控循环
      5. **查询状态**: `getGridStatus(Long gridConfigId)` → 返回运行状态、已成交次数、当前挂单数（不含盈亏计算，MVP 仅展示订单统计）
    - 使用 `@PreDestroy` 确保应用关闭时停止监控和取消订单

  **Must NOT do**:
  - 不要创建 TradingStrategy 抽象接口
  - 不要实现几何网格（只做算术等差）
  - 不要添加盈亏计算（MVP 仅跟踪订单状态）
  - 不要添加风控逻辑

  **Recommended Agent Profile**:
  - **Category**: `deep`
  - **Skills**: []
  - Reason: 核心业务逻辑，涉及并发调度、状态管理、多组件协调，高复杂度

  **Parallelization**:
  - **Can Run In Parallel**: YES (with T9, T11)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 13
  - **Blocked By**: Tasks 5, 7, 8

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/binance/BinanceApiClient.java` — placeLimitOrder, cancelOrder, getOrder 方法签名
  - `src/main/java/com/example/helloworld/binance/BinanceWebSocketClient.java` — getLatestPrice() 获取实时价格
  - `src/main/java/com/example/helloworld/trading/OrderService.java` — placeLimitOrder, cancelOrder, syncOrderStatus
  - `src/main/java/com/example/helloworld/entity/GridConfig.java` — 网格配置字段
  - `src/main/java/com/example/helloworld/entity/GridOrder.java` — 订单状态字段
  - `src/main/java/com/example/helloworld/repository/GridConfigRepository.java` — findByStatus
  - `src/main/java/com/example/helloworld/repository/GridOrderRepository.java` — findByGridConfigIdAndStatus

  **External References**:
  - 网格交易策略原理: 等差网格 — 价格区间 [lower, upper] 分为 N 等份，间距 = (upper - lower) / N

  **WHY Each Reference Matters**:
  - BinanceApiClient: 下单和查询订单的 API 方法
  - OrderService: 通过 Service 层下单（自动持久化）
  - Entity/Repository: 持久化网格配置和订单状态

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 网格价位计算正确
    Tool: Bash
    Preconditions: GridTradingBot 已实现
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 验证 GridTradingBot.class 存在
    Expected Result: 编译成功，核心类存在
    Failure Indicators: 编译错误
    Evidence: .sisyphus/evidence/task-10-compile.txt

  Scenario: 网格启动在 Testnet 上创建订单
    Tool: Bash
    Preconditions: Testnet API 密钥已配置且账户有足够余额（至少 0.01 BTC + 1000 USDT），应用可编译
    Steps:
      1. 创建一个临时的 Spring Boot 测试入口类（如 `GridBotTestRunner.java` 实现 `CommandLineRunner`），在 `run()` 方法中：
         a. 注入 `GridTradingBot` 和 `GridConfigRepository`
         b. 创建一个 `GridConfig` 对象（symbol=BTCUSDT, lowerPrice=当前价*0.95, upperPrice=当前价*1.05, gridCount=3, quantityPerGrid=0.001）
         c. 调用 `gridTradingBot.startGrid(config)`
         d. 打印 "Grid started successfully, configId=" + config.getId()
         e. Thread.sleep(10000) — 等待 10 秒让轮询检测运行
         f. 调用 `gridTradingBot.stopGrid(config.getId())`
         g. 打印 "Grid stopped successfully"
      2. 执行 `./mvnw spring-boot:run` 启动带 TestRunner 的应用
      3. 检查控制台输出包含 "Grid started successfully"
      4. 检查控制台输出包含 "Grid stopped successfully"
      5. 执行 `sqlite3 data/trading.db "SELECT count(*) FROM grid_order"` → 返回 > 0
      6. 删除 GridBotTestRunner.java（临时文件）
    Expected Result: 网格创建订单并记录到数据库，停止时取消订单
    Failure Indicators: API 调用失败、数据库无记录、startGrid 抛出异常
    Evidence: .sisyphus/evidence/task-10-grid-orders.txt
  ```

  **Commit**: YES
  - Message: `feat(trading): add grid trading bot engine`
  - Files: `trading/GridTradingBot.java`
  - Pre-commit: `./mvnw clean compile`

- [ ] 11. CLI 菜单骨架 + 行情显示

  **What to do**:
  - 创建 `src/main/java/com/example/helloworld/cli/TradingCli.java`:
    - 实现 `CommandLineRunner`
    - `@Order(1)` 确保在 Spring Boot 启动完成后运行
    - 注入 `BinanceApiClient`, `BinanceWebSocketClient`
    - 在单独的线程运行交互式菜单循环（不阻塞 Spring Boot 主线程）
    - 主菜单结构：
      ```
      ===== Binance 交易工具 MVP =====
      1. 查看实时价格
      2. 查看买卖盘深度
      3. 查看账户余额
      4. 手动下单
      5. 网格交易管理
      6. 查看交易记录
      0. 退出
      请选择: _
      ```
    - 实现菜单项 1: 查看实时价格
      - 调用 `BinanceWebSocketClient.getLatestPrice()` 或 `BinanceApiClient.getTicker("BTCUSDT")`
      - 显示格式：`BTC/USDT 当前价格: 67,123.45`
    - 实现菜单项 2: 查看买卖盘深度
      - 调用 `BinanceWebSocketClient.getLatestBids()` / `getLatestAsks()` 或 REST API
      - 显示格式：
        ```
        === BTC/USDT 买卖盘 ===
        卖5: 67,200.00  |  0.500
        卖4: 67,180.00  |  1.200
        ...
        买1: 67,100.00  |  2.300
        买2: 67,080.00  |  0.800
        ...
        ```
    - 实现菜单项 3: 查看账户余额
      - 调用 `BinanceApiClient.getAccountInfo()`
      - 显示非零余额资产列表
    - 使用 `Scanner` 读取用户输入
    - 错误输入提示重新选择（不崩溃）

  **Must NOT do**:
  - 不要使用第三方 CLI 框架（JLine, Picocli 等）
  - 不要添加颜色输出
  - 不要实现菜单项 4, 5, 6（后续任务）

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: []
  - Reason: CLI 交互涉及多线程（菜单线程 + Spring Boot 主线程）和用户输入处理

  **Parallelization**:
  - **Can Run In Parallel**: YES (with T9, T10)
  - **Parallel Group**: Wave 3
  - **Blocks**: Tasks 12, 13
  - **Blocked By**: Tasks 5, 8

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/binance/BinanceApiClient.java` — getTicker, getOrderBook, getAccountInfo 方法
  - `src/main/java/com/example/helloworld/binance/BinanceWebSocketClient.java` — getLatestPrice, getLatestBids, getLatestAsks
  - `src/main/java/com/example/helloworld/binance/model/TickerPrice.java` — 价格模型
  - `src/main/java/com/example/helloworld/binance/model/OrderBookEntry.java` — 深度条目模型
  - `src/main/java/com/example/helloworld/binance/model/AccountBalance.java` — 余额模型

  **WHY Each Reference Matters**:
  - API 客户端方法: 需要知道返回类型来格式化 CLI 输出
  - 模型类: 需要知道字段名来显示数据

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: CLI 菜单显示并可交互
    Tool: interactive_bash (tmux)
    Preconditions: 应用可启动，WebSocket 或 REST API 可用
    Steps:
      1. 在 tmux 中执行 `./mvnw spring-boot:run`
      2. 等待菜单显示 "===== Binance 交易工具 MVP ====="
      3. 发送 "1" + Enter → 应显示 BTC/USDT 价格（数字格式）
      4. 等待返回主菜单
      5. 发送 "2" + Enter → 应显示买卖盘深度表格
      6. 等待返回主菜单
      7. 发送 "3" + Enter → 应显示账户余额（即使为空）
      8. 发送 "abc" + Enter → 应提示无效输入，不崩溃
      9. 发送 "0" + Enter → 应用退出
    Expected Result: 所有菜单项正常响应，无效输入不崩溃
    Failure Indicators: 菜单不显示、选项无响应、异常崩溃
    Evidence: .sisyphus/evidence/task-11-cli-menu.txt

  Scenario: 错误输入不导致崩溃
    Tool: interactive_bash (tmux)
    Preconditions: CLI 运行中
    Steps:
      1. 连续输入无效值："xyz", "-1", "999", "" (空回车)
      2. 每次应重新显示菜单
    Expected Result: 程序持续运行，提示重新选择
    Failure Indicators: NumberFormatException、Scanner 异常、程序退出
    Evidence: .sisyphus/evidence/task-11-error-handling.txt
  ```

  **Commit**: YES (groups with T12)
  - Message: `feat(cli): add interactive CLI with market data and manual trading`
  - Files: `cli/TradingCli.java`
  - Pre-commit: `./mvnw clean compile`

- [ ] 12. CLI 手动下单 + 交易记录查看

  **What to do**:
  - 扩展 `TradingCli.java`，实现菜单项 4（手动下单）:
    - 选择 4 后显示子菜单：
      ```
      === 手动下单 (市价单) ===
      1. 买入 BTC
      2. 卖出 BTC
      0. 返回主菜单
      ```
    - 输入数量后确认：`确认买入 0.001 BTC？(y/n): `
    - 调用 `OrderService.placeMarketBuy/Sell()`
    - 显示结果：`下单成功！订单号: 123456, 成交价: 67,100.00, 数量: 0.001`
    - 异常时显示错误信息（不崩溃）
  - 实现菜单项 6（查看交易记录）:
    - 调用 `TradeRecordRepository.findBySymbolOrderByCreatedAtDesc("BTCUSDT")`
    - 显示最近 20 条记录：
      ```
      === 最近交易记录 ===
      时间                  方向    价格        数量      总额
      2024-01-15 14:30:00  BUY   67,100.00   0.001    67.10
      2024-01-15 13:20:00  SELL  67,500.00   0.002    135.00
      ...
      ```

  **Must NOT do**:
  - 不要添加限价单支持（手动只做市价）
  - 不要添加二次确认以外的安全检查
  - 不要添加订单簿查看功能到下单流程

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (depends on T9, T11)
  - **Parallel Group**: Wave 3 (after T9 and T11)
  - **Blocks**: Task 14
  - **Blocked By**: Tasks 9, 11

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/cli/TradingCli.java` — 已有菜单骨架，在此基础上扩展
  - `src/main/java/com/example/helloworld/trading/OrderService.java` — placeMarketBuy/Sell 方法
  - `src/main/java/com/example/helloworld/repository/TradeRecordRepository.java` — findBySymbolOrderByCreatedAtDesc
  - `src/main/java/com/example/helloworld/entity/TradeRecord.java` — 字段名用于格式化输出

  **WHY Each Reference Matters**:
  - TradingCli: 需要在现有菜单循环中添加新 case
  - OrderService: 下单 API 调用
  - TradeRecord: 字段名和类型用于格式化显示

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 手动下单流程完整
    Tool: interactive_bash (tmux)
    Preconditions: 应用运行中，Testnet 配置，Testnet 账户有足够余额（至少 100 USDT 用于买入，至少 0.001 BTC 用于卖出）。如余额不足，预期结果改为验证 "余额不足" 友好错误提示。
    Steps:
      1. 在主菜单输入 "4" → 显示下单子菜单
      2. 输入 "1"（买入 BTC）
      3. 输入数量 "0.001"
      4. 输入 "y" 确认
      5. 检查输出包含 "下单成功" 或合理的 Testnet 响应
      6. 在主菜单输入 "6" → 查看交易记录
      7. 检查刚才的订单出现在列表中
    Expected Result: 下单流程完整，记录持久化并可查看
    Failure Indicators: 下单失败未捕获异常、记录未持久化
    Evidence: .sisyphus/evidence/task-12-manual-order.txt

  Scenario: 下单取消流程
    Tool: interactive_bash (tmux)
    Preconditions: 应用运行中
    Steps:
      1. 进入下单子菜单 → 选择买入 → 输入数量
      2. 确认时输入 "n" → 应返回子菜单，不下单
      3. 输入 "0" → 返回主菜单
    Expected Result: 取消确认后不执行下单
    Failure Indicators: 输入 n 后仍然下单
    Evidence: .sisyphus/evidence/task-12-cancel-order.txt
  ```

  **Commit**: YES (groups with T11)
  - Message: `feat(cli): add interactive CLI with market data and manual trading`
  - Files: `cli/TradingCli.java` (updated)
  - Pre-commit: `./mvnw clean compile`

### Wave 4: Integration

- [ ] 13. CLI 网格交易管理

  **What to do**:
  - 扩展 `TradingCli.java`，实现菜单项 5（网格交易管理）:
    - 选择 5 后显示子菜单：
      ```
      === 网格交易管理 ===
      1. 创建新网格
      2. 查看运行中的网格
      3. 停止网格
      0. 返回主菜单
      ```
    - **创建新网格**：
      - 依次提示输入：交易对（默认 BTCUSDT）、下限价格、上限价格、网格数量、每格数量
      - 显示预览：
        ```
        === 网格预览 ===
        交易对: BTCUSDT
        价格区间: 60,000.00 - 70,000.00
        网格数量: 10
        每格数量: 0.001 BTC
        网格间距: 1,000.00
        预计投入: ~0.005 BTC + ~300 USDT
        确认创建？(y/n):
        ```
      - 确认后调用 `GridTradingBot.startGrid()`
      - 显示创建结果（成功/失败）
    - **查看运行中的网格**：
      - 调用 `GridConfigRepository.findByStatus("RUNNING")`
      - 显示每个网格的基本信息和订单状态统计
    - **停止网格**：
      - 列出运行中的网格，输入 ID 停止
      - 调用 `GridTradingBot.stopGrid()`
      - 显示停止结果

  **Must NOT do**:
  - 不要添加网格编辑功能
  - 不要添加盈亏统计
  - 不要支持几何网格选项

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (depends on T10, T11)
  - **Parallel Group**: Wave 4 (with T14)
  - **Blocks**: Task 14
  - **Blocked By**: Tasks 10, 11

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/cli/TradingCli.java` — 已有菜单骨架和子菜单模式（参考 Task 12 的下单子菜单）
  - `src/main/java/com/example/helloworld/trading/GridTradingBot.java` — startGrid, stopGrid, getGridStatus 方法
  - `src/main/java/com/example/helloworld/entity/GridConfig.java` — 网格配置字段（用于输入提示和预览显示）
  - `src/main/java/com/example/helloworld/repository/GridConfigRepository.java` — findByStatus

  **WHY Each Reference Matters**:
  - TradingCli: 在已有菜单结构中添加网格管理子菜单
  - GridTradingBot: 核心调用入口
  - GridConfig: 字段名决定输入提示和预览显示内容

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 创建网格并查看状态
    Tool: interactive_bash (tmux)
    Preconditions: 应用运行中，Testnet 配置，Testnet 账户有足够余额（至少 0.01 BTC + 1000 USDT 用于网格买卖两侧挂单）。如余额不足，调整网格参数（减少 gridCount 或 quantityPerGrid）或验证 "余额不足" 友好错误提示。
    Steps:
      1. 主菜单输入 "5" → 网格交易子菜单
      2. 输入 "1"（创建新网格）
      3. 依次输入：BTCUSDT, 60000, 70000, 5, 0.001
      4. 检查预览信息包含正确的网格间距计算
      5. 输入 "y" 确认
      6. 检查输出包含 "网格创建成功" 或订单创建信息
      7. 返回子菜单，输入 "2"（查看运行中网格）
      8. 检查刚创建的网格出现在列表中，状态为 RUNNING
    Expected Result: 网格创建、Testnet 下单、状态查看全流程通过
    Failure Indicators: 创建失败、状态未更新、数据库无记录
    Evidence: .sisyphus/evidence/task-13-grid-create.txt

  Scenario: 停止网格并取消订单
    Tool: interactive_bash (tmux)
    Preconditions: 有运行中的网格
    Steps:
      1. 网格子菜单输入 "3"（停止网格）
      2. 输入运行中网格的 ID
      3. 检查输出显示订单取消信息
      4. 输入 "2" 查看运行中网格 → 应为空或不包含已停止的网格
      5. 检查数据库 grid_config 表对应记录状态为 STOPPED
    Expected Result: 网格停止，Testnet 订单取消，状态更新
    Failure Indicators: 订单未取消、状态未更新
    Evidence: .sisyphus/evidence/task-13-grid-stop.txt
  ```

  **Commit**: YES
  - Message: `feat(cli): add grid trading management to CLI`
  - Files: `cli/TradingCli.java` (updated)
  - Pre-commit: `./mvnw clean compile`

- [ ] 14. 端到端集成 + 清理

  **What to do**:
  - **集成验证**：
    - 确保应用启动后 WebSocket 自动连接（在 `@PostConstruct` 或 `ApplicationReadyEvent` 中启动 BinanceWebSocketClient）
    - 确保应用退出时 `@PreDestroy` 正确清理：停止网格、关闭 WebSocket、取消所有挂单
    - 确保 SQLite WAL 模式生效（检查 PRAGMA 设置）
  - **配置验证**：
    - 添加 Testnet/主网配置切换注释到 `application.yml`（注释中说明如何切换到主网 URL）
    - 确保所有日志级别合理（INFO 为主，不过多 DEBUG）
  - **清理**：
    - 保留 `HelloController.java`（作为健康检查端点 /hello）
    - 确保无未使用的 import
    - 确保无 TODO/FIXME 注释残留（除了刻意的 v2 标记）
    - 确保 `data/` 目录在 `.gitignore` 中
  - **创建 `src/main/java/com/example/helloworld/config/ConfigException.java`**:
    - 第 3 个（也是最后一个）自定义异常类
    - 用于配置相关错误（如缺少 API 密钥）
  - **添加启动检查**: 应用启动时检查 BINANCE_API_KEY 和 BINANCE_API_SECRET 是否已设置，未设置则打印警告日志（不阻止启动）。公共行情端点（ticker、depth）无需密钥可正常使用；需要认证的功能（账户余额、下单、网格交易）在调用时检查密钥，缺失则显示友好错误提示而非崩溃

  **Must NOT do**:
  - 不要删除 HelloController（保留为健康检查）
  - 不要添加 README.md
  - 不要添加 Docker 配置
  - 不要添加第 4 个自定义异常类

  **Recommended Agent Profile**:
  - **Category**: `deep`
  - **Skills**: []
  - Reason: 端到端集成需要理解所有组件的协作方式，需要系统性思考

  **Parallelization**:
  - **Can Run In Parallel**: NO (depends on all previous tasks)
  - **Parallel Group**: Wave 4 (after T12 and T13)
  - **Blocks**: F1-F4
  - **Blocked By**: Tasks 12, 13

  **References**:
  **Pattern References**:
  - `src/main/java/com/example/helloworld/HelloWorldApplication.java` — 主类，可能需要添加 `@EnableScheduling`
  - `src/main/java/com/example/helloworld/binance/BinanceWebSocketClient.java` — startStreaming 方法，需要在启动时调用
  - `src/main/java/com/example/helloworld/trading/GridTradingBot.java` — @PreDestroy 清理逻辑
  - `src/main/java/com/example/helloworld/cli/TradingCli.java` — 菜单退出逻辑
  - `src/main/resources/application.yml` — 全部配置项
  - `.gitignore` — 确认 data/ 已添加

  **WHY Each Reference Matters**:
  - HelloWorldApplication: 可能需要添加注解或 Bean 配置
  - WebSocketClient: 确保生命周期管理正确
  - GridTradingBot: 确保 @PreDestroy 在关闭时取消所有 Testnet 订单
  - application.yml: 最终配置审查

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: 完整端到端流程
    Tool: interactive_bash (tmux)
    Preconditions: Testnet API 密钥已配置，Testnet 账户有足够余额（至少 0.01 BTC + 1000 USDT），tmux 已安装
    Steps:
      1. 执行 `./mvnw clean compile` → exit code 0
      2. 在 tmux 中执行 `BINANCE_API_KEY=xxx BINANCE_API_SECRET=yyy ./mvnw spring-boot:run`
      3. 等待菜单显示
      4. 输入 "1" → 查看价格 → 应显示 BTC/USDT 价格
      5. 输入 "2" → 查看深度 → 应显示买卖盘
      6. 输入 "3" → 查看余额 → 应显示账户信息
      7. 输入 "5" → "1" → 创建网格 → 输入参数 → 确认 → 应创建成功
      8. 输入 "5" → "2" → 查看网格 → 应显示运行中网格
      9. 输入 "5" → "3" → 停止网格 → 应停止成功
      10. 输入 "6" → 查看交易记录
      11. 输入 "0" → 退出
      12. 检查日志无异常、无 API 密钥泄露
      13. 检查 `data/trading.db` 存在且有数据
    Expected Result: 全部功能正常工作，无崩溃，数据持久化成功
    Failure Indicators: 任何步骤崩溃、数据未持久化、API 密钥泄露
    Evidence: .sisyphus/evidence/task-14-e2e.txt

  Scenario: 无 API 密钥时的降级行为
    Tool: interactive_bash (tmux)
    Preconditions: 不设置环境变量
    Steps:
      1. 执行 `./mvnw spring-boot:run`（不设置 API 密钥环境变量）
      2. 等待应用启动 → 应有警告日志（如 "BINANCE_API_KEY not set"）但不崩溃
      3. 菜单应该显示
      4. 尝试查看价格（菜单项 1）→ 应正常显示价格（Binance ticker 是公共端点，无需密钥）
      5. 尝试查看深度（菜单项 2）→ 应正常显示深度（公共端点）
      6. 尝试查看余额（菜单项 3）→ 应显示友好的错误提示（如 "未配置 API 密钥，无法查询账户"），而非堆栈跟踪
      7. 尝试手动下单（菜单项 4）→ 应显示友好的错误提示，不崩溃
    Expected Result: 无密钥时公共行情功能（价格、深度）正常工作；需密钥的功能（余额、下单、网格）显示友好错误提示；应用不崩溃
    Failure Indicators: 应用启动失败、公共行情无法查看、未捕获异常导致崩溃
    Evidence: .sisyphus/evidence/task-14-no-keys.txt

  Scenario: 应用关闭时资源清理
    Tool: interactive_bash (tmux)
    Preconditions: 有运行中的网格
    Steps:
      1. 启动网格后，发送 Ctrl+C 关闭应用
      2. 检查日志是否有 "Stopping grid" 或类似清理信息
      3. 检查日志无 "Exception" 或 "Error" 在关闭阶段
    Expected Result: 优雅关闭，WebSocket 断开，订单取消
    Failure Indicators: 关闭时抛出异常、资源未释放
    Evidence: .sisyphus/evidence/task-14-shutdown.txt
  ```

  **Commit**: YES
  - Message: `feat: end-to-end integration and cleanup`
  - Files: 多个文件（wiring + cleanup）
  - Pre-commit: `./mvnw spring-boot:run` (验证启动成功)

---

## Final Verification Wave (MANDATORY — after ALL implementation tasks)

> 4 review agents run in PARALLEL. ALL must APPROVE. Present consolidated results to user and get explicit "okay" before completing.

- [ ] F1. **Plan Compliance Audit** — `oracle`
  Read the plan end-to-end. For each "Must Have": verify implementation exists (read file, run command). For each "Must NOT Have": search codebase for forbidden patterns — reject with file:line if found. Check evidence files exist in .sisyphus/evidence/. Compare deliverables against plan.
  Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT`

- [ ] F2. **Code Quality Review** — `unspecified-high`
  Run `./mvnw clean compile`. Review all changed files for: `as any`, empty catches, console.log in prod, commented-out code, unused imports. Check for `double`/`float` usage in financial calculations (MUST be BigDecimal). Check for hardcoded Binance URLs. Check API key logging.
  Output: `Build [PASS/FAIL] | BigDecimal [PASS/FAIL] | No Hardcoded URLs [PASS/FAIL] | No Key Logging [PASS/FAIL] | VERDICT`

- [ ] F3. **Real Manual QA** — `unspecified-high`
  Start from clean state. Set BINANCE_API_KEY and BINANCE_API_SECRET env vars (testnet keys). Run `./mvnw spring-boot:run` in tmux. Execute EVERY CLI menu option. Start grid bot, verify orders placed on testnet. Stop grid bot, verify orders cancelled. Check data/trading.db has records. Save all evidence screenshots/output.
  Output: `Scenarios [N/N pass] | Integration [N/N] | Edge Cases [N tested] | VERDICT`

- [ ] F4. **Scope Fidelity Check** — `deep`
  For each task: read "What to do", read actual code. Verify 1:1 — everything in spec was built, nothing beyond spec was built. Check "Must NOT do" compliance: no abstract exchange interfaces, no strategy patterns, no DTO explosion, no extra exception classes, no Javadoc bloat, no Web endpoints. Flag unaccounted changes.
  Output: `Tasks [N/N compliant] | Guardrails [N/N respected] | Unaccounted [CLEAN/N files] | VERDICT`

---

## Commit Strategy

| Commit | Scope | Message | Files | Pre-commit Check |
|--------|-------|---------|-------|-----------------|
| 1 | T1 | `chore: init git repo with .gitignore` | `.gitignore` | — |
| 2 | T2+T3+T4 | `chore: upgrade to Java 11, add Binance SDK + SQLite deps and config` | `pom.xml`, `application.yml`, config classes | `./mvnw clean compile` |
| 3 | T5 | `feat(binance): add Binance REST API client wrapper` | binance package | `./mvnw clean compile` |
| 4 | T6+T7 | `feat(data): add JPA entities and repositories for trading data` | entity + repository packages | `./mvnw clean compile` |
| 5 | T8 | `feat(binance): add WebSocket market data streaming` | WebSocket client | `./mvnw clean compile` |
| 6 | T9 | `feat(trading): add order service for spot trading` | OrderService | `./mvnw clean compile` |
| 7 | T10 | `feat(trading): add grid trading bot engine` | GridTradingBot | `./mvnw clean compile` |
| 8 | T11+T12 | `feat(cli): add interactive CLI with market data and manual trading` | cli package | `./mvnw clean compile` |
| 9 | T13 | `feat(cli): add grid trading management to CLI` | TradingCli updates | `./mvnw clean compile` |
| 10 | T14 | `feat: end-to-end integration and cleanup` | wiring + cleanup | `./mvnw spring-boot:run` |

---

## Success Criteria

### Verification Commands
```bash
./mvnw clean compile           # Expected: BUILD SUCCESS
./mvnw spring-boot:run         # Expected: "Started HelloWorldApplication" in logs
ls -la data/trading.db         # Expected: file exists, size > 0
# CLI interaction: select menu options → valid output
# Grid bot: start → testnet orders visible → stop → orders cancelled
```

### Final Checklist
- [ ] All "Must Have" present
- [ ] All "Must NOT Have" absent
- [ ] `./mvnw clean compile` passes
- [ ] `./mvnw spring-boot:run` starts successfully
- [ ] CLI 菜单可交互
- [ ] 网格交易在 Testnet 上可运行
- [ ] SQLite 数据持久化正常
