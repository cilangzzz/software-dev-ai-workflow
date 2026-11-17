# 阶段6：编写配置层文档

## 6.1 有独立配置模块时

为配置模块创建 `docs/{模块}/README.md` 包含：

- 环境列表和区分方式（profile 激活方式、部署位置）
- 配置文件命名规则
- 关键配置项说明（数据源、Redis、第三方密钥的**键名与作用**，禁止写入真实密钥值）
- 环境差异矩阵

## 6.2 无独立配置模块时

配置散落在各业务模块（yml / properties / 启动类）时，在文档根目录创建全局配置文档 `docs/_config.md`：

```markdown
# 配置文档

## 环境
| 环境 | 激活方式 | 部署位置 | 用途 |
|------|---------|---------|------|
| dev | spring.profiles.active=dev（默认） | 本地 | 日常开发 |
| prod | 启动参数 --spring.profiles.active=prod | 生产服务器 | 线上 |

## 配置文件清单
| 文件 | 内容 | 环境差异 |
|------|------|---------|
| application.yml | 公共配置、MyBatis、日志 | 无 |
| application-dev.yml | 本地数据源、Redis | - |
| application-prod.yml | 生产数据源、密钥占位 | ${DB_PASSWORD} 环境变量注入 |

## 关键配置项
| 配置键 | 作用 | 默认值 | 影响范围 |
|--------|------|--------|---------|
| spring.datasource.url | 数据库连接 | - | 全模块 |
| project.oss.bucket | 对象存储桶 | dev-bucket | oss 模块 |

## 环境差异矩阵
| 配置组 | dev | prod |
|--------|-----|------|
| 数据源 | localhost:3306 | 内网域名 |
| 日志级别 | DEBUG | INFO |
```

在主索引 CLAUDE.md 的「环境配置」章节链接到 `_config.md`。

## 6.3 采集方法

```bash
# 找出所有配置文件
find . -name "application*.yml" -o -name "application*.properties" -o -name "bootstrap*.yml" | grep -v target

# 对比环境差异
diff <(cat application-dev.yml) <(cat application-prod.yml)

# 找出被 @Value / @ConfigurationProperties 引用的配置键
grep -rn "@Value\|@ConfigurationProperties" --include="*.java" src/ | head -30
```

## 6.4 完成规则

- 配置文档中**禁止出现真实密码、密钥、token**，一律写占位符或"见环境变量/配置中心"
- 写完后在 `_progress.md` 中将阶段6标记为 `✅ 已完成`；无配置内容可写时标记为 `✅ 已完成（无独立配置，已并入主索引）`
