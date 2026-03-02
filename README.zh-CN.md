# Unbrowse - 智能 API 技能发现与执行引擎

[English](./README.md) | 中文

## 概述

Unbrowse 是一款面向 AI 代理的下一代网页交互工具。它不像传统浏览器自动化那样渲染像素，而是将每个网站底层调用的 API 反向工程为可复用的结构化端点契约。

AI 代理只需描述意图（如"搜索 Google 热门搜索"），Unbrowse 就会从技能市场中查找或实时捕获对应的 API 端点，返回结构化 JSON 数据，整个过程仅需 50-200 毫秒。

> 安全提示：数据捕获和执行默认在本地进行，凭证仅保存在本地电脑上。习得的 API 契约仅在捕获后发布到共享技能市场。

## 为什么需要 Unbrowse？

当 AI 公司构建代理时，都会遇到同样的困境：**浏览器对机器毫无意义。**

浏览器自动化需要加载整个页面才能提取一个数据点，速度慢、不稳定、成本高昂。当前所有方案都有局限：

| 方案 | 实现方式 | 为何失败 |
|------|----------|----------|
| **计算机视觉** | 截图 + 点击坐标 | 每次操作 30-60 秒，每页面 $0.10+，UI 变化即失效 |
| **网页爬虫** | 解析 HTML 为结构化数据 | 需持续维护，被反爬虫拦截，无法处理认证 |
| **MCP 服务器** | 手动为每个网站构建集成 | 互联网上有 10 亿+ 网站，MCP 服务器只有约 50 个，永远无法覆盖 1% |

AI 时代的 Web 不会建立在浏览器之上，而会建立在 API 之上。

## 核心功能

### 智能意图解析

- 自然语言描述需求，AI 自动查找或捕获对应 API
- 语义向量搜索，从技能市场匹配最相关的技能
- 意图缓存机制，5 分钟 TTL 加速重复请求

### 实时 API 捕获

- 无头浏览器导航，记录所有网络流量
- 自动从 HAR 流量中提取 API 端点
- 智能评分和过滤，保留最可靠的端点

### 技能市场

- 共享技能库，所有用户都可受益
- 技能生命周期管理（active/deprecated/disabled）
- 自动验证机制，每 6 小时检测端点健康状态

### 多认证支持

- 交互式登录（首次认证）
- YOLO 模式（复用 Chrome 现有会话）
- Cookie 直接读取（无需启动浏览器）

## 快速开始

### 安装

```bash
npx skills add https://github.com/skyconnfig/openbrower --skill unbrowse
```

或手动安装：

```bash
git clone https://github.com/skyconnfig/openbrower.git
cd openbrower
bun install
```

### 运行

```bash
# 启动本地服务器
bun start

# 开发模式（热重载）
bun dev
```

服务启动后默认监听 `http://127.0.0.1:6969`

### 首次使用

1. 首次启动时，服务器会自动注册并生成 API 密钥
2. 凭证信息保存在 `~/.unbrowse/config.json`
3. 支持的客户端：Claude Code、Cursor、Codex、Windsurf 等

## 工作原理

### 意图解析流程

```
用户请求 → 路由缓存(5分钟) → 技能市场搜索 → 实时捕获 → DOM解析
```

1. **路由缓存** - 5 分钟 TTL，最近解析过的意图直接命中
2. **技能市场搜索** - 语义向量搜索，综合评分（相似度 40% + 可靠性 30% + 新鲜度 15% + 验证状态 15%）
3. **实时捕获** - 无头浏览器记录流量，反向工程 API 端点，发布新技能
4. **DOM 回退** - 若无 API 端点（静态/SSR 网站），从渲染的 HTML 中提取结构化数据

### 技能生命周期

- **active** - 已发布，可查询和执行
- **deprecated** - 可靠性低（连续失败后自动触发）
- **disabled** - 端点不可用（验证失败）

## API 参考

### 核心端点

| 方法   | 端点                      | 描述                         |
|--------|---------------------------|------------------------------|
| POST   | `/v1/intent/resolve`     | 解析意图，搜索市场或实时捕获 |
| POST   | `/v1/skills/:id/execute` | 执行指定技能                 |
| POST   | `/v1/auth/login`         | 交互式浏览器登录             |
| POST   | `/v1/search`             | 全局语义搜索                 |
| POST   | `/v1/search/domain`      | 限定域名的语义搜索           |
| GET    | `/v1/skills`             | 列出所有市场技能             |
| GET    | `/v1/stats/summary`     | 平台统计信息                 |
| GET    | `/health`                | 健康检查                     |

### 使用示例

```bash
# 解析意图
curl -X POST http://127.0.0.1:6969/v1/intent/resolve \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{"intent": "获取Google热门搜索", "domain": "google.com"}'

# 执行技能
curl -X POST http://127.0.0.1:6969/v1/skills/sk_xxx/execute \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{}'
```

## 性能对比

| 指标   | 浏览器自动化 | Unbrowse |
|--------|-------------|----------|
| 每次操作耗时 | 5-30 秒    | 50-200 毫秒 |
| 稳定性   | UI/选择器变化即失效 | API 契约稳定 |
| 成本     | 每页面 $0.10+   | 约降低 90%     |
| 输出格式 | 原始 HTML/截图  | 结构化 JSON  |
| 维护成本 | 持续维护        | 市场自愈      |

## 项目结构

```
src/
├── index.ts              # Fastify 服务器入口 (端口 6969)
├── api/routes.ts         # HTTP 路由定义
├── orchestrator/         # 意图解析管道
├── execution/            # 技能/端点执行 + 重试逻辑
├── capture/              # 无头浏览器流量录制
├── reverse-engineer/     # HAR 解析 → 端点提取
├── extraction/           # DOM 结构化数据提取
├── marketplace/          # 后端 API 客户端
├── client/               # 代理注册与配置管理
├── auth/                 # 交互式登录 + Cookie 提取
├── vault/                # 加密凭证存储 (AES-256-CBC)
├── transform/            # 字段投影 + 契约漂移检测
├── verification/         # 定期端点健康检查
├── ratelimit/            # 请求限流
├── types/                # TypeScript 类型定义
├── domain.ts             # 域名工具
└── logger.ts             # 日志模块
```

## 配置说明

### 运行时目录

```
~/.unbrowse/config.json                # API 密钥、代理 ID、注册信息
~/.unbrowse/vault/credentials.enc     # 加密凭证存储
~/.unbrowse/vault/.key                 # 加密密钥 (权限 0600)
~/.unbrowse/skill-cache/               # 本地技能清单缓存
~/.unbrowse/profiles/<domain>/         # 域名级 Chrome 配置
~/.unbrowse/logs/unbrowse-YYYY-MM-DD.log  # 每日日志
```

### 环境变量

| 变量                      | 默认值                   | 描述                     |
|---------------------------|--------------------------|--------------------------|
| PORT                      | 6969                     | 服务器端口               |
| HOST                      | 127.0.0.1                | 服务器绑定地址           |
| UNBROWSE_URL              | http://localhost:6969    | API 基础 URL            |
| UNBROWSE_API_KEY          | 自动生成                 | API 密钥覆盖            |
| UNBROWSE_TOS_ACCEPTED     | -                        | 非交互式接受服务条款    |
| UNBROWSE_NON_INTERACTIVE  | -                        | 跳过 readline 提示      |

## 安全特性

### 凭证安全

- 所有凭证加密存储（AES-256-CBC）
- 本地 vault 机制，敏感信息不外泄
- 401/403 响应自动删除过期凭证

### 变更保护

- 非 GET 端点（POST/PUT/DELETE）需显式确认
- `dry_run: true` - 预览执行结果
- `confirm_unsafe: true` - 明确用户同意
- GET 端点自动执行，变更操作需用户授权

## 技术栈

- **运行时**: Bun
- **Web 框架**: Fastify
- **浏览器**: Playwright
- **类型**: TypeScript
- **存储**: 本地文件系统 + 加密 vault

## 许可证

AGPL-3.0 - 查看 [LICENSE](LICENSE) 了解更多

## 相关链接

- [技能市场](https://beta-api.unbrowse.ai)
- [官方文档](https://docs.unbrowse.ai)
- [GitHub](https://github.com/skyconnfig/openbrower)
