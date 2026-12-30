# Starter

> 同一前端、同一套 API 契约，Java / Rust / Go 三种后端实现的通用后台开发基座。

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Starter 是一个面向后台管理系统的通用开发模板。它提供同一套前端界面和统一 API 契约，后端可选择 Java、Rust 或 Go 实现，内置用户、角色、菜单、字典、组织架构等系统管理模块，适合作为中后台项目的起步基座。

## 项目定位

Starter 不是完整业务系统，也不是生产级成品，而是一个可扩展的后台开发基座：

- 同一套前端，三种后端任选其一
- 同一份 OpenAPI 契约，保证接口行为一致
- 内置常见系统管理模块
- 适合学习、二次开发、团队内部模板

## 核心特性

- **前端基于 TagTag UI**：使用 `@tagjs/ui` 最新版，开箱即用的后台外壳与通用组件
- **三后端实现**：Java / Rust / Go 提供一致的接口行为
- **统一 API 契约**：`contracts/openapi.yaml` 作为接口唯一事实来源
- **系统管理模块**：用户、角色、菜单、字典、组织架构
- **统一响应与错误格式**：分页、错误码、校验错误保持一致
- **数据库可选**：支持 SQLite / MySQL
- **本地开发**：前端、后端、数据库分别在本机启动
- **可扩展**：后续可接入审计日志、文件管理、定时任务、工作流等模块

## 内置模块

| 模块 | 说明 | 状态 |
|---|---|---|
| 用户管理 | 账号、状态、密码重置、用户角色关联 | 规划中 |
| 角色管理 | 角色维护、权限分配、数据范围 | 规划中 |
| 菜单管理 | 菜单树、路由、按钮权限 | 规划中 |
| 字典管理 | 字典类型、字典项、状态管理 | 规划中 |
| 组织架构管理 | 部门树、岗位、成员关系 | 规划中 |

> 状态请根据实际进度调整为：规划中 / 开发中 / 已完成。

## 实现说明

前端采用 **TagTag UI（`@tagjs/ui`）最新版**，它是一个基于 Vue 3 与 Nuxt UI 的开源企业级前端基座，提供 AppShell、导航、标签页、通用业务组件与设计令牌。`@tagjs/ui` 目前迭代较快，允许在 minor 版本中调整 API，升级时请关注 changelog 并运行完整测试。

三种后端的具体框架、库和工具由各子项目自行选择，详见对应子项目 README。项目只约定 API 契约和三端行为一致。

## 架构

```text
┌──────────────────────────────┐
│      TagTag UI (@tagjs/ui)   │
│   Vue 3 + Nuxt UI 后台外壳    │
└──────────────┬───────────────┘
               │ HTTP / JSON
               ▼
┌──────────────────────────────┐
│      OpenAPI Contract        │
│   contracts/openapi.yaml     │
└──────────────┬───────────────┘
               │
     ┌─────────┼─────────┐
     ▼         ▼         ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│  Java   │ │  Rust   │ │   Go    │
│ Backend │ │ Backend │ │ Backend │
└────┬────┘ └────┬────┘ └────┬────┘
     └───────────┼───────────┘
                 ▼
       SQLite / MySQL
```

三后端任选其一启动即可，不需要同时启动。

## 目录结构

```text
starter/
├── frontend/                 # 前端实现（TagTag UI）
├── backends/
│   ├── java/                 # Java 后端实现
│   ├── rust/                 # Rust 后端实现
│   └── go/                   # Go 后端实现
├── contracts/
│   └── openapi.yaml          # API 契约
├── scripts/
│   └── db/                   # 数据库初始化脚本
├── docs/
│   ├── api-conventions.md    # API 约定
│   └── development.md        # 开发说明
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

## 快速开始

### 环境要求

以下为当前最新稳定版本的参考要求：

- **前端（TagTag UI）**：Node.js ≥ **22.22.3**（推荐 24 LTS），pnpm 12[reference:4]
- **数据库**：SQLite 3.55+ 或 MySQL 8.4+
- **Java 后端**：JDK 17+，**Spring Boot 4.2.1**（Spring Boot 4 最新稳定版）
- **Rust 后端**：Rust stable，Axum 0.8.x，SQLx 0.9.x
- **Go 后端**：Go 1.24+（推荐 1.24.13），Chi 5.5.x / Gin 1.13.x

具体版本以各子项目 README 为准。

### 1. 克隆项目

```bash
git clone https://github.com/<owner>/<repo>.git
cd starter
```

### 2. 初始化数据库

数据库可选 SQLite 或 MySQL，按各后端配置选择其一。

**SQLite 示例：**

```bash
# 直接使用本地数据库文件，无需单独启动服务
sqlite3 starter.db < scripts/db/init.sqlite.sql
```

**MySQL 示例：**

```bash
mysql -u root -p -e "CREATE DATABASE starter CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p starter < scripts/db/init.mysql.sql
```

数据库连接信息请按各后端配置文件修改。

### 3. 启动任一后端

三后端默认使用相同 API 前缀 `/api/v1`，默认端口建议统一为 `8080`。实际端口和启动方式以各子项目 README 为准。

**Java（Spring Boot 4）示例：**

```bash
cd backends/java
./mvnw spring-boot:run
```

**Rust 示例：**

```bash
cd backends/rust
cargo run
```

**Go 示例：**

```bash
cd backends/go
go run ./cmd/server
```

### 4. 启动前端

前端使用 TagTag UI（`@tagjs/ui`）。如果从零初始化一个带完整后台外壳的项目，可以使用官方 CLI：

```bash
pnpm dlx @tagjs/cli example vue my-console
```

如果 `frontend/` 目录已就绪，直接安装依赖并启动：

```bash
cd frontend
pnpm install
pnpm dev
```

前端通过环境变量指定后端地址，示例：

```bash
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

> 变量名和配置方式可按 TagTag UI 的实际约定调整，但需在文档中说明。

### 默认端口

| 服务 | 默认端口 |
|---|---|
| 前端 | 5173 |
| 后端 | 8080 |
| MySQL | 3306 |
| SQLite | 无（本地文件） |

> 如果同时启动多个后端，请修改各自端口，避免冲突。

## 配置说明

各后端配置方式由实现自行决定，常见形式包括：

- 配置文件：`application.yml`、`.env`、`config.yaml` 等
- 环境变量
- 启动参数

数据库通过配置选择 SQLite 或 MySQL，例如配置数据库类型、文件路径或连接串。具体字段以各子项目 README 为准。

前端通过环境变量配置后端地址，例如：

```bash
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

> 变量名和配置方式可按 TagTag UI 或前端构建工具的实际约定调整，但需在文档中说明。

## API 契约与一致性

`contracts/openapi.yaml` 是接口的唯一事实来源。

三后端需要保持以下行为一致：

- REST 路径和请求方法一致
- 分页参数和返回结构一致
- 错误码和错误响应格式一致
- 校验规则一致
- 时间格式统一为 UTC ISO8601
- 健康检查接口一致，例如 `/healthz`

统一错误响应示例：

```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User not found",
    "details": {}
  }
}
```

## 开发约定

- 新增或修改接口，先更新 `contracts/openapi.yaml`
- 三后端实现保持行为一致
- 数据库变更提供 migration 脚本，并兼容 SQLite / MySQL
- 前端不写后端特有逻辑
- 提交前运行对应子项目的测试和检查
- 新增模块需同步更新文档
- 框架、库和工具选型由各子项目自行决定，但需在子项目 README 中说明
- 依赖优先跟随各生态最新稳定版，升级前通过测试验证
- `@tagjs/ui` 迭代较快，升级前请阅读 changelog 并运行前端回归测试

## 路线图

- [ ] 用户管理
- [ ] 角色管理
- [ ] 菜单管理
- [ ] 字典管理
- [ ] 组织架构管理
- [ ] 登录认证与权限校验
- [ ] 统一分页、错误码、参数校验
- [ ] OpenAPI 契约与三端一致性测试
- [ ] 前端路由与菜单权限联动
- [ ] SQLite / MySQL 双数据库适配
- [ ] 审计日志
- [ ] 文件管理
- [ ] 定时任务
- [ ] 部署文档

## 贡献

欢迎提交 Issue 和 Pull Request。

参与贡献前请阅读：

- `CONTRIBUTING.md`
- `docs/development.md`
- `docs/api-conventions.md`

新增功能建议遵循以下流程：

1. 先讨论需求和接口设计
2. 更新 OpenAPI 契约
3. 实现 Java / Rust / Go 三端
4. 补充测试
5. 更新前端和文档

## License

本项目基于 [Apache-2.0](LICENSE) 开源。
