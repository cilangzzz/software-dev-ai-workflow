---
领域: Java/Spring Boot
---

# Spring Boot 项目脚手架规范

> 新建 Spring Boot 项目时的标准模板，包含目录结构、依赖版本管理、配置体系、数据库初始化、打包启动、文档要求、中间件集成和可观测性接入。
> 搭配 [java-code.md](java-code.md) 一起使用。新建项目或新增模块时按本规范执行。

---

## 一、项目整体目录结构

### 1.1 单模块项目（功能模块 ≤ 3 个）

```
project-name/
├── doc/
│   └── sql/                          # 数据库脚本（V版本号__描述.sql）
├── bin/
│   ├── start.sh                      # 启动脚本
│   └── stop.sh                       # 停止脚本
├── src/main/java/com/example/{project}/
│   ├── controller/                   # 接入层（按业务域分子包）
│   ├── service/                      # 业务层（接口 + impl/）
│   ├── dao/                          # 数据访问层（Mapper 接口）
│   ├── domain/                       # 数据库实体 DO
│   ├── vo/                           # 请求/响应对象（Request/Response/PageRequest）
│   ├── config/                       # 配置类（MybatisConfig、OpenApiConfig、RedisConfig...）
│   ├── exception/                    # BizException、ErrorCode、GlobalExceptionHandler
│   ├── constants/                    # 常量与枚举
│   ├── utils/                        # 工具类（仅项目特有的）
│   └── {Project}Application.java     # 启动类
├── src/main/resources/
│   ├── application.yml               # 公共配置
│   ├── application-dev.yml           # 开发环境
│   ├── application-prod.yml          # 生产环境
│   ├── logback-spring.xml            # 日志配置
│   └── mapper/                       # MyBatis XML（与 Mapper 同名）
├── pom.xml
├── README.md
└── .gitignore
```

### 1.2 多模块项目（功能模块 > 3 个，或需要共享基础库）

```
project-name/
├── project-dependencies/             # 可选：BOM 统一版本管理
├── project-common/                   # 基础层：工具类、异常体系、常量、通用 Request/Response
├── project-dao/                      # 数据层：Mapper、DO、SQL 初始化脚本
├── project-service/                  # 业务层：Service 接口 + 实现（按业务域子包）
├── project-web/                      # 接入层：Controller、全局配置、启动类
├── doc/sql/
├── bin/
└── pom.xml                           # 父 POM（packaging=pom，统一 dependencyManagement）
```

**依赖方向（严格单向，禁止逆向/循环）：**

```
web → service → dao → common
      ↓
    domain（DO 定义在 dao 层，service/web 引用）
```

- common 不得依赖任何业务模块
- dao 不依赖 service/web
- DO 只在 dao 层定义；对外传输一律经 vo 层转换，**禁止 DO 直接出 Service 边界**

---

## 二、依赖与版本管理

- 父 POM 通过 `spring-boot-starter-parent`（或公司 BOM）统一版本，子模块**不写版本号**，全部由 `dependencyManagement` 管理
- 业务依赖集中在父 POM 的 `dependencyManagement` 中声明，子模块只声明 `groupId/artifactId`
- 常用版本基线（以实际项目为准，同一项目内必须统一）：

| 依赖 | 基线 | 说明 |
|------|------|------|
| Spring Boot | 3.x（JDK 17+）/ 2.7.x（JDK 8） | 二选一，与 JDK 匹配 |
| MyBatis-Plus | 3.5.x | 含分页插件、逻辑删除 |
| MySQL Connector | 8.x | 与服务端版本匹配 |
| Hutool | 5.8.x | 工具库，避免重复造轮子 |
| Lombok | 随 BOM | 全局开启 |
| springdoc-openapi | 2.x（SB3）/ 1.x（SB2） | Swagger 文档 |

- **禁止引入与 Spring Boot 自带功能重复的库**（如额外的 JSON 库，统一用 Jackson）
- 新增依赖前先确认 BOM 中已有；两个依赖传递冲突时在父 POM 显式排除

---

## 三、配置文件体系

- `application.yml`：公共配置 + `spring.profiles.active` 默认值（dev）
- `application-{env}.yml`：环境差异配置，环境集合固定为 `dev / test / prod`（可扩展）
- 配置项命名统一 kebab-case：`spring.datasource.url`、`project.mq.topic-order` ✅
- 项目自有配置统一挂在项目前缀下（如 `project.*`），用 `@ConfigurationProperties(prefix = "project.xxx")` 绑定为配置类，**禁止在业务代码里散落 `@Value` 读同一个前缀**
- 敏感信息（数据库密码、第三方密钥）不进 git：环境变量注入 `${DB_PASSWORD}` 或外部配置中心；仓库内占位并注明来源
- 每个环境文件头部注释说明用途与部署位置；**新增配置必须同步补齐所有环境文件**

---

## 四、数据库初始化与迁移

- 脚本统一放 `doc/sql/`，命名 `V{版本号}__{描述}.sql`（Flyway 风格）：`V1.0.0__init.sql`、`V1.1.0__add_workspace.sql`
- 初始化脚本包含：建库（utf8mb4）、建表、初始数据（字典、管理员账号）
- 所有业务表必备字段：`id BIGINT` 主键、`create_time`、`update_time`、`deleted`（逻辑删除）
- 索引随建表脚本一起创建；唯一约束用唯一索引兜底（不只靠代码校验）
- 已上线环境的 schema 变更只允许追加新脚本，**禁止修改历史脚本**

---

## 五、打包与启动

- `spring-boot-maven-plugin` 打可执行 fat jar；多模块项目只在 web/启动模块配置 repackage
- Profile 与环境对应：`mvn clean package -P prod -DskipTests`
- 启动脚本要点：

```bash
# bin/start.sh 核心参数
nohup java -server \
  -Xms1g -Xmx1g -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=logs/ \
  -jar project-web.jar \
  --spring.profiles.active=prod \
  > logs/start.out 2>&1 &
```

- 停止用 `kill`（优雅）+ 超时后 `kill -9`；脚本内等待进程退出并输出结果
- 启动后健康检查：`curl -f http://localhost:8080/actuator/health` 失败则脚本退出非 0

---

## 六、文档要求（新建项目必须齐备）

| 文件 | 位置 | 必备内容 |
|------|------|---------|
| README.md | 项目根 | 项目简介、技术栈、环境要求、本地启动步骤、目录说明 |
| CLAUDE.md | 项目根 | AI 开发指南：构建命令、包结构与依赖方向、规范摘要、模块索引（≤150行） |
| 接口文档 | 运行时 | springdoc UI 开启；类 `@Tag`、方法 `@Operation`、字段 `@Schema` |
| SQL 文档 | doc/sql/ | 每个脚本头部注释说明对应的需求/模块 |

---

## 七、中间件集成要点

### 7.1 Redis

- key 命名 `{project}:{module}:{business}:{id}`，前缀常量集中在 `RedisKeyConstants`
- **所有缓存必须设置 TTL**，禁止永久 key；缓存更新用"先更新库，再删缓存"
- 缓存对象可序列化（Jackson 泛型类型注意 `activateDefaultTyping` 安全配置）

### 7.2 MySQL

- 连接池用 HikariCP（默认），显式配置 `maximum-pool-size`、`connection-timeout`
- 时区统一 `serverTimezone=Asia/Shanghai`；字符集 utf8mb4

### 7.3 消息队列（如有）

- 生产者：先落库再发消息；消息体带 traceId 与业务唯一键
- 消费者：**幂等处理**（唯一键 + 去重表/Redis setnx）；失败重试要有上限与死信处理

### 7.4 对象存储 / 第三方 API

- 统一封装为独立 Client 类（`config` + `client/`），禁止在 Service 中直接拼 HTTP 调用
- 超时必须显式设置（连接/读取），失败降级路径明确

---

## 八、可观测性

- 日志：`logback-spring.xml` 滚动文件（按天 + 大小双触发），`INFO` 到文件、`ERROR` 单独文件；保留期 ≥ 14 天
- traceId：过滤器/拦截器生成并放入 MDC，日志 pattern 中输出 `%X{traceId}`，跨服务通过 header 传递
- Actuator：暴露 `health`、`info`；生产环境禁用 `env`、`beans` 等敏感端点（或加防护）
- 业务指标（可选）：关键动作计数（创建/失败/外部调用耗时）接入 Micrometer → Prometheus

---

## 九、新建项目检查清单

- [ ] 目录结构符合第一章（单模块/多模块对应正确）
- [ ] 父 POM 统一版本管理，子模块无硬编码版本号
- [ ] `application-{dev,test,prod}.yml` 齐备，敏感信息走环境变量
- [ ] `doc/sql/V1.0.0__init.sql` 可重复执行（幂等：`CREATE TABLE IF NOT EXISTS` 或全新环境）
- [ ] 全局异常处理器 + 统一响应 `RestResult` + 错误码分段就位
- [ ] MyBatis-Plus 分页插件、逻辑删除、字段自动填充（create_time/update_time）配置完成
- [ ] springdoc 接口文档可访问，注解齐全
- [ ] logback 滚动日志 + traceId 就位
- [ ] bin/start.sh、stop.sh 可用，健康检查通过
- [ ] README.md + CLAUDE.md 符合第六章要求
