# Go 学习计划 — numbus-go 博客 API

基于本项目的整洁架构和技术栈，按依赖关系由浅入深排列。每个阶段独立可学，建议顺序推进。

---

## 阶段一：项目骨架与基础设施

先理解项目是怎么跑起来的。

| 主题 | 对应代码 | 学什么 |
|------|----------|--------|
| 配置管理 — Viper | `config/config.go` | 多环境配置、结构体绑定、env 覆盖 |
| 日志 — Zerolog | `pkg/logger/` | 结构化日志、日志级别 |
| HTTP 服务 — Fiber v3 | `pkg/httpserver/` | 路由、中间件、优雅关闭 |
| 启动流程 | `cmd/app/main.go` → `internal/app/app.go` | signal 处理、生命周期管理 |

### 学习要点

- Viper 如何从 yaml/env 加载配置并绑定到 Go struct
- Zerolog 的链式调用和零分配设计
- Fiber 的路由注册、Group 分组、中间件链
- `os/signal` + channel 实现优雅关闭

### 练习

- [ ] 新增一个配置项（如 `app.debug`），在启动时打印到日志
- [ ] 给 HTTP Server 加一个 `/health` 端点返回服务状态

---

## 阶段二：整洁架构核心

项目最重要的设计思想。理解层与层之间的依赖方向。

| 主题 | 对应代码 | 学什么 |
|------|----------|--------|
| Entity 层 | `internal/entity/` | 领域模型定义，不依赖任何框架 |
| UseCase 层（接口） | `internal/usecase/contracts.go` | 业务逻辑抽象，输入输出分离 |
| Repo 层（接口） | `internal/repo/contracts.go` | 依赖倒置，面向接口编程 |
| Controller 层 | `internal/controller/http/` | HTTP 请求处理、参数校验、响应格式 |
| 依赖注入 — Wire | `internal/app/wire.go` | 编译期 DI，Provider/Injector |

### 核心原则

```
依赖方向：controller → usecase ← repo

- usecase 定义接口（contracts.go）
- repo 实现接口（persistence/、cache/、storage/）
- controller 调用 usecase 接口
- 内层不知道外层的存在
```

### 学习要点

- 为什么 usecase 层定义 repo 接口而不是 repo 层自己定义
- Wire 的 Provider Set 和 Injector 是怎么组装依赖的
- input/output 包如何隔离 HTTP 请求体和业务逻辑

### 练习

- [ ] 画出 Post 功能的依赖关系图（从 controller 到 repo）
- [ ] 新增一个最简单的 entity + usecase 接口 + repo 接口（不用实现）

---

## 阶段三：数据层

| 主题 | 对应代码 | 学什么 |
|------|----------|--------|
| PostgreSQL 连接 | `pkg/postgres/` | 连接池、Options 模式 |
| ORM — GORM | `internal/repo/persistence/` | 模型映射、CRUD、关联查询 |
| 代码生成 — GORM Gen | `internal/repo/persistence/gen/`、`cmd/gen/` | 类型安全查询、自动生成 |
| 数据库迁移 — golang-migrate | `migrations/`、`cmd/migrate/` | 版本化 schema 管理 |
| Redis | `pkg/redis/`、`internal/repo/cache/` | 缓存、验证码存储、Token 黑名单 |

### 学习要点

- Go 中 Options 模式（Functional Options）的惯用写法
- GORM 的 Model 定义、Hook、Preload、Scopes
- GORM Gen 生成的 query 包如何提供类型安全的查询
- golang-migrate 的 up/down 迁移文件命名规则
- Redis 在项目中的三种用途：缓存、会话存储、发布订阅

### 练习

- [ ] 读懂 `pkg/postgres/options.go` 的 Options 模式，仿写一个
- [ ] 用 `cmd/gen` 为一个新表生成 GORM Gen 代码
- [ ] 写一条新的 migration 文件，加一个字段

---

## 阶段四：认证与安全

| 主题 | 对应代码 | 学什么 |
|------|----------|--------|
| JWT 认证 | `internal/usecase/auth/` | Access/Refresh Token、RSA 密钥对 |
| 中间件鉴权 | `internal/controller/http/middleware/` | 路由守卫、角色区分（admin/user） |
| 2FA — TOTP | `internal/usecase/auth/admin/` | 双因素认证、恢复码 |
| 验证码 — base64Captcha | `internal/usecase/captcha/` | 图形验证码生成与校验 |
| 密码哈希 — bcrypt | auth 相关 usecase | `golang.org/x/crypto` |

### 学习要点

- Access Token（短期）+ Refresh Token（长期）的双 Token 机制
- RSA 非对称签名 vs HMAC 对称签名的区别和选择
- Fiber 中间件如何拦截请求、注入用户信息到 context
- TOTP 的原理：基于时间的一次性密码
- bcrypt 为什么比 MD5/SHA 更适合存密码

### 练习

- [ ] 用 `cmd/keys` 生成一对 RSA 密钥，理解公钥验签/私钥签发
- [ ] 追踪一个需要登录的 API 请求，看 middleware 如何校验 token
- [ ] 理解 Refresh Token 轮换和黑名单机制

---

## 阶段五：业务功能全链路

挑 1-2 个完整功能，从 HTTP 请求到数据库走通全链路。

### 推荐路线 A：文章 CRUD

```
请求进入
  → controller/http/admin/post.go（参数绑定、校验）
  → usecase/content/（业务逻辑、slug 生成、标签关联）
  → repo/persistence/（GORM 查询、事务）
  → 返回 response
```

### 推荐路线 B：评论 + 点赞

```
请求进入
  → controller/http/v1/comment.go
  → usecase/comment/（提交评论、Toggle 点赞）
  → repo/persistence/（关联查询、计数更新）
  → notification（评论通知）
```

### 推荐路线 C：文件上传

```
请求进入
  → controller 获取上传参数
  → usecase/file/（生成预签名 URL、保存元数据）
  → repo/storage/（MinIO presigned URL）
  → repo/persistence/（文件记录入库）
```

### 练习

- [ ] 完整追踪「创建文章」从请求到入库的每一步
- [ ] 仿照现有功能，新增一个简单的 CRUD 模块（如「公告」）
- [ ] 理解 `bizcode` 包如何统一业务错误码

---

## 阶段六：进阶技术

| 主题 | 对应代码 | 学什么 |
|------|----------|--------|
| MinIO 对象存储 | `pkg/minio/`、`internal/repo/storage/` | S3 兼容 API、presigned URL |
| SSE 实时推送 | `pkg/ssehub/`、`internal/usecase/notification/` | 服务端推送、订阅/取消订阅 |
| 外部 API 集成 | `internal/repo/webapi/` | OpenAI、Google Translate 调用 |
| 参数校验 — Validator v10 | controller 层 request 结构体 | struct tag 校验、自定义规则 |
| Swagger 文档 | `docs/`、controller 注解 | swag 注解语法、文档自动生成 |
| 邮件发送 — Gomail | `internal/usecase/email/` | SMTP 发送 |
| 浏览量缓冲 | `internal/repo/viewbuffer/` | 批量写入、内存缓冲减少 DB 压力 |

### 学习要点

- Presigned URL 的工作原理：客户端直传对象存储，服务端不中转文件
- SSE vs WebSocket：单向推送场景下 SSE 更轻量
- 如何封装第三方 API 调用并放在 repo 层（webapi）
- Validator 的 struct tag 语法和自定义校验函数
- ViewBuffer 的设计：先写内存，定时批量刷入数据库

### 练习

- [ ] 读懂 `pkg/ssehub/hub.go` 的订阅机制，画出事件流转图
- [ ] 给一个 request 结构体加自定义校验规则
- [ ] 理解 viewbuffer 的 flush 时机和并发安全设计

---

## 学习方法建议

1. **先读后写** — 每个阶段先读懂现有代码，再尝试加一个小功能
2. **跟着数据流走** — 从 HTTP 请求进来，追踪到数据库写入，再返回响应
3. **一次只学一个新概念** — 比如先搞懂 Wire 怎么注入的，再去看 GORM Gen
4. **善用 git blame** — 看每个文件的演进历史，理解为什么这样设计
5. **写注释给自己** — 学习阶段可以在代码旁写理解笔记，后续删掉

## 技术栈速查

| 技术 | 用途 | 文档 |
|------|------|------|
| Fiber v3 | HTTP 框架 | https://docs.gofiber.io |
| GORM | ORM | https://gorm.io/docs |
| GORM Gen | 类型安全查询生成 | https://gorm.io/gen |
| Wire | 编译期依赖注入 | https://github.com/google/wire |
| Viper | 配置管理 | https://github.com/spf13/viper |
| Zerolog | 结构化日志 | https://github.com/rs/zerolog |
| golang-migrate | 数据库迁移 | https://github.com/golang-migrate/migrate |
| go-redis | Redis 客户端 | https://redis.uptrace.dev |
| MinIO Go SDK | 对象存储 | https://min.io/docs/minio/linux/developers/go/API.html |
| golang-jwt | JWT 库 | https://github.com/golang-jwt/jwt |
| Validator v10 | 参数校验 | https://github.com/go-playground/validator |
| base64Captcha | 图形验证码 | https://github.com/mojocn/base64Captcha |
| Swag | Swagger 文档生成 | https://github.com/swaggo/swag |
| Gomail | 邮件发送 | https://github.com/go-gomail/gomail |
| openai-go | OpenAI API | https://github.com/openai/openai-go |
| go-googletrans | Google 翻译 | https://github.com/Conight/go-googletrans |
