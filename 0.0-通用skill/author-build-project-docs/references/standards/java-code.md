---
领域: Java/Spring Boot
---

# Java 代码规范

> 本规范用于指导 AI 代码生成和人工开发，涵盖命名、常量、OOP、集合、并发、异常、日志、Controller/Service/数据访问、单元测试、注释、安全等全维度约束。
> 搭配 [springboot-scaffold.md](springboot-scaffold.md) 一起使用。生成代码时**逐条对照，不确定的条目以本规范为准**。

---

## 一、命名规范

### 1.1 包名

- 全小写，只用字母和数字，不使用下划线和大写：`com.example.project.service.user` ✅
- 按业务域分子包，不按技术类型在顶层散落：`controller/user`、`service/user` ✅

### 1.2 类名

| 类型 | 规则 | 示例 |
|------|------|------|
| 普通类 | UpperCamelCase | `WorkspaceService` |
| Controller | 资源名 + `Controller` | `WorkspaceController` |
| Service 接口 | 资源名 + `Service` | `WorkspaceService` |
| Service 实现 | 接口名 + `Impl` | `WorkspaceServiceImpl` |
| Mapper/DAO | 实体名 + `Mapper`（MyBatis-Plus 用 `Mapper`，自定义 DAO 用 `Dao`） | `WorkspaceMapper` |
| 数据库实体 | 实体名 + `DO` | `WorkspaceDO` |
| 请求对象 | 动词 + 实体 + `Request` | `CreateWorkspaceRequest` |
| 响应对象 | 实体 + `Response` 或 `DTO` | `WorkspaceResponse` |
| 分页请求 | 实体 + `PageRequest` | `WorkspacePageRequest` |
| 枚举 | 名词，不加 `Enum` 后缀 | `WorkspaceStatus` |
| 异常 | 语义 + `Exception` | `WorkspaceNotFoundException` |
| 常量类 | 复数名词或 `Constants` | `RedisKeyConstants` |

### 1.3 方法名

- lowerCamelCase，动词开头，语义完整
- 统一动词前缀：

| 操作 | 前缀 | 示例 |
|------|------|------|
| 查单个 | `get` | `getWorkspaceById` |
| 查列表（不分页） | `list` | `listActiveWorkspaces` |
| 查分页 | `page` | `pageWorkspace` |
| 新增 | `create` | `createWorkspace` |
| 修改 | `update` | `updateWorkspace` |
| 删除 | `delete` | `deleteWorkspace` |
| 统计 | `count` | `countByStatus` |
| 判断 | `is/has/can` | `hasPermission` |

- ❌ 禁止无意义命名：`doProcess`、`handleData`、`process2`

### 1.4 变量与常量

- 局部变量/成员变量：lowerCamelCase，禁止拼音（通用领域词除外，如 `sharded` 场景的 `fencheng` ❌ → 用英文）
- 常量：UPPER_SNAKE_CASE，`static final`，按语义分组放在常量类中
- **禁止魔法值**：循环边界、状态码、字符串字面量超过一次使用必须提取常量或枚举

```java
// ❌
if (user.getStatus() == 3) { ... }

// ✅
if (WorkspaceStatus.DISABLED.getCode().equals(user.getStatus())) { ... }
```

---

## 二、常量与枚举

- 固定取值集合一律用枚举，枚举携带 `code` + `description`，提供 `fromCode` 静态方法
- 错误码用 `ErrorCode` 枚举，按模块分段（见第八章）
- Redis key 前缀、配置项 key、MQ topic 统一定义在常量类中，禁止散落在业务代码里

```java
@Getter
@AllArgsConstructor
public enum WorkspaceStatus {
    ACTIVE(1, "启用"),
    DISABLED(2, "停用");

    private final Integer code;
    private final String description;

    public static WorkspaceStatus fromCode(Integer code) {
        return Arrays.stream(values()).filter(s -> s.code.equals(code))
                .findFirst().orElseThrow(() -> new IllegalArgumentException("未知状态: " + code));
    }
}
```

---

## 三、OOP 与类设计

- 单一职责：一个类只做一件事；Service 方法超过 80 行必须拆私有方法
- 所有可变成员变量必须有明确归属，禁止在工具类中保存可变状态（工具类构造器私有 + 全静态方法）
- 优先组合而非继承；继承层次不超过 3 层
- Lombok 使用规则：
  - `@Data` 仅用于 DTO/VO/DO；**Service/Component 禁止 `@Data`**（会生成 equals/hashCode 引发问题）
  - Service 实现类用 `@RequiredArgsConstructor` + `private final` 注入，禁止字段 `@Autowired`
  - 需要自定义 equals/hashCode 的实体不要用 `@Data`（改用 `@Getter @Setter` + 手写）
- 重写 `equals` 必须同时重写 `hashCode`
- 接口方法默认不加 `public` 修饰符；实现类方法加 `@Override`

---

## 四、集合与并发

### 4.1 集合

- 返回集合**禁止返回 null**：无数据返回空集合（`Collections.emptyList()` / MyBatis-Plus 的 `list()` 天然如此）
- 判空统一用 `CollUtil.isEmpty()`（hutool）或 `list == null || list.isEmpty()`，禁止 `list.size() > 0` 判断非空
- 遍历中删除元素用 `Iterator.remove()` 或 `removeIf()`，禁止 `for` 循环内直接 `list.remove()`
- Stream 使用场景：转换/过滤/聚合链清晰时用；包含副作用（修改外部状态）的禁止用 Stream

### 4.2 并发

- **禁止使用 `Executors.newFixedThreadPool` 等快捷方法创建线程池**（无界队列会 OOM），必须手动 `new ThreadPoolExecutor(...)` 并明确核心参数与拒绝策略
- 共享可变集合必须用 `ConcurrentHashMap`，禁止 `Collections.synchronizedMap` 包装 HashMap 做高并发场景
- `SimpleDateFormat` 非线程安全，禁止作为静态成员共享；用 `DateTimeFormatter`（hutool 的 `DateUtil` 内部已处理）
-异步任务必须显式传递上下文（租户ID、用户ID、traceId），禁止依赖 ThreadLocal 隐式继承（跨线程池会丢失）

---

## 五、异常处理

### 5.1 异常体系

- 业务异常统一继承 `BizException`（或项目基类 `ServiceException`），携带 `ErrorCode`
- 错误码按模块分段，全局唯一：通用 1xxxxx、模块A 2xxxxx、模块B 3xxxxx……
- Controller **不写 try-catch**，统一走 `GlobalExceptionHandler`
- 禁止捕获异常后不处理（空 catch）或仅 `e.printStackTrace()`

### 5.2 Service 层双层 catch 模式

```java
@Override
public Long createWorkspace(CreateWorkspaceRequest request) {
    try {
        // 1. 业务校验：不满足条件抛 BizException（携带 ErrorCode）
        // 2. 业务逻辑
        // 3. 返回结果
    } catch (BizException e) {
        throw e;  // 业务异常原样抛出，保留错误码
    } catch (Exception e) {
        log.error("创建工作空间失败, request={}", request, e);
        throw new BizException(WorkspaceErrorCode.CREATE_FAILED);  // 未知异常包装后抛出
    }
}
```

### 5.3 事务与异常

- `@Transactional(rollbackFor = Exception.class)` 显式指定回滚类型（默认只回滚 RuntimeException）
- 事务方法内**禁止捕获异常后吞掉**（会导致事务不回滚）
- 事务内禁止 RPC/HTTP 调用、消息发送等外部 IO（先落库，事务提交后再发，用 `TransactionSynchronization` 或 MQ 事务消息）

---

## 六、日志规范

- 统一 `@Slf4j`（Lombok），**禁止** `System.out.println`、`e.printStackTrace()`
- 占位符 `{}` 传参，禁止字符串拼接和 `String.format`

```java
// ❌
log.debug("查询工作空间" + id);
// ✅
log.debug("查询工作空间, id={}", id);
```

- `error` 级别必须带异常对象：`log.error("创建失败, code={}", code, e)`，禁止只打 `e.getMessage()`
- 日志级别：ERROR（影响功能的失败）、WARN（可自动恢复的异常/降级）、INFO（关键业务动作：创建/删除/状态变更）、DEBUG（调试细节，生产默认关闭）
- 外部调用（RPC/HTTP/第三方 API）前后各一条日志，包含入参摘要与耗时
- 日志内容禁止出现明文密码、token、身份证、手机号（脱敏后输出）

---

## 七、Controller 规范

- `@RestController` + 类级 `@RequestMapping("/api/v1/{resource}")`，URL 全小写、多单词用 `-` 分隔：`/api/v1/workspace-member` ✅
- 返回统一 `RestResult<T>`，**禁止直接返回实体或 null**
- 参数校验：`@RequestBody` 搭配 `@Valid`，校验注解写在 Request 字段上（`@NotBlank` `@Size` `@Pattern` `@Email`）
- 每个方法必须有 `@Operation(summary = "...")`（springdoc），类上有 `@Tag(name = "...")`
- Controller 只做：参数接收 → 调 Service → 包装返回。**禁止在 Controller 写业务逻辑、直接调 Mapper**
- 分页参数统一 `pageNo`（从1开始）+ `pageSize`，返回 `PageResult<T>`（含 `total`）

---

## 八、Service 规范

- 接口 + 实现分离；实现类 `@Service` + `@RequiredArgsConstructor`
- `@Transactional(rollbackFor = Exception.class)` 标注在需要事务的方法上（查询方法不加）
- 方法体不超过 80 行，圈复杂度不超过 10；超过必须拆私有方法（私有方法不加事务注解，跟随外层事务）
- 跨 Service 调用优先注入接口；同模块内禁止循环依赖（出现循环依赖说明职责划分有问题，重构而非 `@Lazy`）
- 业务校验失败抛 `BizException(ErrorCode)`，**禁止返回 boolean 表示成败**

---

## 九、数据访问与 SQL

### 9.1 MyBatis-Plus

- Mapper 继承 `BaseMapper<DO>`，简单 CRUD 直接用内置方法，**禁止重复手写 XML**
- 复杂查询写 XML；XML 与 Mapper 同名，放在 `resources/mapper/` 下
- 多参数必须加 `@Param("name")`，XML 中用 `#{name}` 引用
- **`${}` 仅用于动态表名/列名等白名单场景，一切外部输入走 `#{}`**（防 SQL 注入）
- 逻辑删除：DO 加 `@TableLogic`，全局配置 `logic-delete-field: deleted`
- 分页用 `Page<T>` + 分页插件，禁止 `LIMIT` 手写拼接

### 9.2 SQL 约束

- **禁止 `SELECT *`**，明确列出字段（DO 查询用 `select` 指定列或默认全字段映射除外）
- **禁止无 WHERE 的 UPDATE/DELETE**（代码评审红线）
- 大表查询必须命中索引；新查询上线前 `EXPLAIN` 检查
- 批量插入用 `insertBatch`（MyBatis-Plus）或 XML `foreach`，单批不超过 1000 条
- 统计类查询禁止在 Java 内存中过滤全表数据（先 SQL 聚合，再返回）

### 9.3 表设计必备字段

所有业务表必须有：`id`（BIGINT 主键）、`create_time`、`update_time`、`creator/updater`（如需审计）、`deleted`（逻辑删除）。字段名小写下划线，与 DO 驼峰自动映射。

---

## 十、单元测试

- 测试类与被测类同包：`WorkspaceServiceImplTest`
- 命名 `方法名_场景_期望结果`：`createWorkspace_duplicateCode_throwsException`
- AAA 结构（Arrange-Act-Assert），每个测试方法只验证一个场景
- 依赖用 Mockito mock，**单元测试禁止连数据库、网络、Redis**（集成测试另行分层）
- 核心 Service 方法覆盖率目标 ≥ 80%；异常分支必须覆盖

---

## 十一、注释与文档

- 所有 public 接口方法必须有 Javadoc：说明用途、参数含义（非名字复述）、返回值、抛出的业务异常
- **复杂业务逻辑必须写中文行注释说明"为什么"**，而非"做了什么"（代码本身说明做了什么）
- TODO 注释必须带负责人和背景：`// TODO(zhangsan): 等权限服务上线后替换为远程校验，issue-123`
- 禁止保留注释掉的大段死代码（删掉，git 历史里有）
- Swagger 注解：类 `@Tag`、方法 `@Operation`、字段 `@Schema(description)`，请求/响应字段必须有中文说明

---

## 十二、性能与安全

- 循环内禁止数据库查询（N+1）：改批量查询 + 内存组装，或 JOIN
- 大对象（文件、大 JSON）禁止整块读入内存，流式处理
- 敏感操作（删除、转账、权限变更）必须记录操作日志（操作人、时间、前后状态）
- 密码用 BCrypt 存储，**禁止明文/MD5/SHA1**；token 用 SecureRandom 生成
- 对外接口必须鉴权（默认拒绝，白名单放行）；内部接口用内部 token 或网络隔离
- 幂等：写操作接口通过唯一业务键 + 数据库唯一索引兜底，防重复提交
