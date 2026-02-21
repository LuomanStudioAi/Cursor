# LUMOS 系统架构 v3.0 — 修正版

**版本**: v3.0  
**前置文档**: 架构重分析报告 v2.0 + 架构师审查报告 v1.0  
**核心修正**: 重新定义开发模式假设、技术选型全面对齐 2026 最佳实践  
**根本约束**: 一人团队 + AI Agent 无人值守开发 + 快速交付 + 长期可扩展  

---

## 第零章 前提修正：什么是"AI 无人值守"

### 修正前的理解（错误）

> 系统上线后，AI 在运行中的系统内进行无人值守的自主开发和决策。

### 修正后的理解（正确）

1. **开发过程是无人值守的**：人类给出任务描述，AI Agent（如 Cursor Agent）独立完成编码、测试、提交。人类不逐行审查代码，而是验收产出物。
2. **上线后系统中 AI 是参与者而非主导者**：Claude 等 LLM 在系统的特定环节参与工作（NLP 处理、知识提炼、回复生成），但不自主决定做什么。系统的调度、流程控制、数据流转由确定性代码控制。
3. **开发人员不是专业程序员**：人类的角色是产品负责人和业务决策者，不具备也不需要专业编程能力。所有技术决策、编码、调试由 AI Agent 完成。人类用自然语言描述需求，用肉眼验收结果。
4. **一人团队的含义**：一个人类负责产品方向、业务决策、最终验收。所有编码、测试、部署由 AI Agent 在 Cursor 中完成。

### 这个修正对架构的影响

| 维度 | 影响 |
|------|------|
| 基础设施复杂度 | 必须最小化。一个人无法同时运维 PostgreSQL + Redis + Qdrant + MinIO + n8n + Prometheus + Grafana 七个服务 |
| 技术栈统一性 | 必须单语言主导。AI Agent 在单一技术栈内的产出质量远高于跨栈开发 |
| 代码可理解性 | 必须对 AI Agent 友好。清晰的目录结构、强类型、完整的 Pydantic 模型、详细的 .cursor/rules |
| 调试成本 | 组件越少越好。每多一个外部依赖，就多一类故障排查路径 |
| 部署方式 | 必须极简。`git push` 即部署，不需要人手动操作 |
| 任务描述方式 | 必须是自然语言。任务卡不写代码、不写技术术语（除非不可避免），用业务意图描述需求 |
| 开发过程自动化 | 从代码生成到测试到部署，全链路自动化。人只在关键节点做"通过/不通过"判断 |
| 问题排查 | 系统必须自己能报告健康状态。人不会读日志文件，需要 Admin 界面直接展示系统状态 |

---

## 第一章 开发原则

这是整个项目的元规则。所有架构决策、技术选型、任务拆分都必须服从这些原则。

### 1.1 核心身份：开发人员不是程序员

本项目的"开发人员"是业务负责人，不是专业程序员。这意味着：

| 传统开发 | 本项目 |
|---------|--------|
| 人写代码，AI 辅助 | **AI 写代码，人辅助** |
| 人看 PR diff 审查代码质量 | **人看产出物审查业务正确性** |
| 人写技术文档 | **AI 写技术文档，人写业务需求描述** |
| 人决定技术方案 | **AI 决定技术方案，人决定业务方案** |
| 人调试 bug | **AI 调试 bug，人描述现象** |

#### 对架构的约束

- **任务卡用自然语言写**。不要求人写 SQL、API schema、函数签名。任务卡描述"做什么"和"做完什么样"，AI 自己决定"怎么做"
- **错误信息必须人类可读**。系统出错时，Admin 界面显示的不是 stack trace，而是"淘宝采集失败：Cookie 已过期，请在设置页面重新登录"
- **配置通过界面操作**。不要求人编辑 YAML/JSON 配置文件。所有可变配置在 Admin 界面用表单管理
- **.cursor/rules 是系统最重要的文档**。它不是给人看的，是给 AI Agent 看的。写得越详细，AI 产出越好

### 1.2 核心流程：最大化自动化，人只做验收

开发过程中，人类只在以下节点介入：

```
┌──────────────────────────────────────────────────────────┐
│                     开发工作流                            │
│                                                          │
│  人：用自然语言描述需求                                    │
│   ↓                                                      │
│  AI Agent：理解需求 → 编写代码 → 编写测试 → 运行测试        │
│   ↓                                                      │
│  自动化：CI 流水线检查（ruff 格式 + pytest 测试 + 类型检查） │
│   ↓                                                      │
│  AI Agent：CI 通过 → 自动 commit + push                   │
│   ↓                                                      │
│  自动化：Coolify 自动拉取 → 构建 → 部署                    │
│   ↓                                                      │
│  人：打开系统看效果 → 通过 / 用自然语言描述问题              │
│   ↓（如有问题）                                           │
│  AI Agent：根据问题描述修复 → 重复上述流程                  │
└──────────────────────────────────────────────────────────┘
```

#### 自动化清单

| 环节 | 自动化方式 | 人的参与 |
|------|-----------|---------|
| 代码编写 | AI Agent 在 Cursor 中完成 | 无 |
| 代码格式化 | ruff format 自动执行 | 无 |
| 代码检查 | ruff check + pyright 在 CI 中运行 | 无 |
| 单元测试 | pytest 在 CI 中自动运行 | 无 |
| 数据库迁移 | Alembic autogenerate + CI 验证 | 无（AI 审核生成的迁移文件） |
| 构建 Docker 镜像 | Coolify 自动触发 | 无 |
| 部署到生产 | git push → 自动部署 | 无 |
| 结果验收 | — | **人打开系统看效果** |
| 需求调整 | — | **人用自然语言描述** |

#### 对架构的约束

- **CI 必须是全自动的**。GitHub Actions 在每次 push 时自动运行 lint + test，失败时 AI Agent 自己修复
- **部署必须是零操作的**。不需要人执行任何命令，git push 后一切自动发生
- **验收必须是可视化的**。人不看终端输出，不看日志。Admin 界面必须直接展示系统每个环节的状态：采集了多少、处理了多少、生成了多少、有什么问题
- **测试必须自给自足**。AI Agent 写完代码必须同时写测试，不依赖人来验证技术正确性。人只验证业务正确性

### 1.3 任务卡格式规范

传统任务卡充满技术术语，本项目的任务卡对人和 AI 分别优化：

#### 任务卡结构

```
## 任务标题（一句话说清做什么）

### 业务目标（给人看）
用自然语言描述这个任务完成后，系统会多出什么能力，用户能做什么事。
不写技术实现细节。

### 完成标准（给人验收用）
- [ ] 具体的、可观察的验收条件
- [ ] 用"打开页面能看到什么"或"执行操作后会发生什么"来描述
- [ ] 不用技术指标描述，用业务结果描述

### 技术上下文（给 AI Agent 看）
- 涉及的模块和文件路径
- 相关的数据模型
- 依赖的前置任务
- 需要遵守的 .cursor/rules 中的哪些规则
```

#### 示例对比

**传统写法（不适合本项目）**：

> 实现 POST /api/v1/sense/jobs 接口，接收 CrawlJobCreate schema（含 connector: str, config: dict, schedule: Optional[str]），创建 CrawlJob 记录并写入 PostgreSQL，返回 201 + CrawlJob schema。使用 async def，依赖注入 AsyncSession。

**本项目写法**：

> **任务：创建采集任务的功能**
>
> **业务目标**：让用户能在管理后台创建一个新的数据采集任务，比如"每天早上 8 点采集淘宝店铺的客服对话"。
>
> **完成标准**：
> - 后端有一个 API 能接收采集任务的信息并保存到数据库
> - 任务信息包括：要采集哪个平台、采集频率、相关配置
> - 创建成功后返回任务详情
> - 有对应的测试覆盖
>
> **技术上下文**：
> - 模块：app/sense/
> - 数据表：crawl_jobs（参见 ARCHITECTURE_V3.md 第五章）
> - 前置任务：INFRA-004（数据库初始化）
> - 遵守：backend.mdc 中的 API 约定和数据库约定

### 1.4 开发原则总结

| # | 原则 | 含义 |
|---|------|------|
| 1 | **AI 为主，人为辅** | 代码、测试、技术文档全部由 AI 编写。人只写业务需求和验收反馈 |
| 2 | **自然语言优先** | 任务描述、需求文档、问题反馈全部用自然语言。不要求人写任何代码或技术规格 |
| 3 | **自动化一切可自动化的** | 格式化、检查、测试、构建、部署全自动。人的操作只有"描述需求"和"打开系统看效果" |
| 4 | **验收而非审查** | 人不审查代码质量（那是 AI + CI 的事），人验收业务结果（功能对不对、流程通不通） |
| 5 | **可视化优于日志** | 系统状态通过 Admin 界面直接展示，不要求人去服务器看日志或跑命令 |
| 6 | **规范驱动产出质量** | .cursor/rules 写得越详细、越具体，AI Agent 的产出越一致、越高质量 |
| 7 | **出错时人描述现象** | "点了采集按钮没反应"而非"500 Internal Server Error in crawl_jobs router"。AI 根据现象自己定位问题 |

---

## 第二章 架构核心决策（不变）

v2.0 文档中以下洞察经审查确认正确，本版本继承：

1. **三元能力模型**：Sense（感知）→ Knowledge（知识）→ Execute（执行）是所有业务需求的底层抽象
2. **统一感知层**：所有外部数据采集共用一套 Signal 管道，不在各业务域中重复实现
3. **分层解耦原则**：底层越稳定、上层越易变，业务变化不影响底层
4. **旧系统包裹策略**：Strangler Fig Pattern，包裹而非替换

以下内容从第二章开始全部重新推导。

---

## 第三章 架构形态：模块化单体

### 3.1 为什么不是微服务

v2.0 文档暗示了微服务架构（各层独立部署、Redis Streams 做进程间通信）。对于一人 + AI Agent 团队，这是过度设计：

| 微服务代价 | 一人团队承受能力 |
|-----------|----------------|
| 每个服务独立部署、监控、日志 | 无法同时运维 5+ 个服务 |
| 服务间网络调用需要处理超时/重试/熔断 | 复杂度换来的弹性此阶段用不到 |
| 分布式事务和一致性 | 一个人调试分布式 bug 极其痛苦 |
| Docker 编排 + 服务发现 | 日常运维开销吞噬开发时间 |

### 3.2 模块化单体（Modular Monolith）

所有代码在一个 Python 进程中运行，通过 Python 包（package）实现模块隔离。模块间通过函数调用通信，不经过网络。只有 PostgreSQL 和 Qdrant 是外部进程。

```
┌─────────────────────────────────────────────┐
│              FastAPI Application             │
│                                             │
│  ┌─────────┐ ┌─────────┐ ┌───────────────┐ │
│  │  Sense   │ │  Brain  │ │   Knowledge   │ │
│  │ Package  │→│ Package │→│    Package    │ │
│  └─────────┘ └─────────┘ └───────────────┘ │
│  ┌─────────┐ ┌──────────────────────────┐   │
│  │Workflow │ │       Domains            │   │
│  │ Package │ │  customer / growth / mfg │   │
│  └─────────┘ └──────────────────────────┘   │
│  ┌──────────────────────────────────────┐   │
│  │         Core (auth/config/db)        │   │
│  └──────────────────────────────────────┘   │
└──────────────────┬──────────┬───────────────┘
                   │          │
            ┌──────┴──┐  ┌───┴────┐
            │PostgreSQL│  │ Qdrant │
            │(数据+队列)│  │(向量库)│
            └─────────┘  └────────┘
```

### 3.3 模块间边界规则

虽然在同一个进程内，但模块间遵守严格边界：

| 规则 | 说明 |
|------|------|
| 模块通过 Service 层暴露接口 | 不允许直接 import 其他模块的内部函数或 ORM Model |
| 每个模块有自己的 `services.py` | 这是模块唯一的对外 API，其他模块只能调用这里的函数 |
| 数据库表归属明确 | 每张表归属一个模块，其他模块不能直接 SQL 查询该表，必须通过 Service |
| 未来拆分路径 | 如果某个模块需要独立部署，将 Service 层函数替换为 HTTP 调用即可 |

### 3.4 为什么这对 AI Agent 更友好

- AI Agent 处理单个仓库比多个仓库高效得多
- 函数调用比 HTTP 调用更容易编写正确的代码
- 类型检查器（mypy/pyright）可以跨模块检查类型一致性
- 重构时 AI Agent 可以通过全局搜索确认影响范围

---

## 第四章 技术选型（2026 最佳实践）

### 4.1 选型总表

| 领域 | 选型 | 版本 | 理由 | 替代方案 |
|------|------|------|------|---------|
| **语言** | Python | 3.12+ | AI 生态最完整；LLM 对 Python 代码生成质量最高；FastAPI 异步性能满足需求 | — |
| **后端框架** | FastAPI | 0.115+ | 异步原生、Pydantic 集成、OpenAPI 自动生成、LLM streaming 原生支持 | Django（CRUD 强但异步弱） |
| **包管理器** | uv | latest | 2026 Python 标准工具，替代 pip/poetry/pyenv，10-100x 更快，AI Agent 用它最简单 | poetry（已过时） |
| **代码质量** | ruff | latest | 替代 flake8+isort+black，单工具完成所有检查和格式化，AI Agent 提交前自动运行 | — |
| **类型检查** | pyright | latest | 比 mypy 更快，VS Code / Cursor 原生集成 | mypy |
| **数据库** | PostgreSQL | 16 | 主库 + 队列（SKIP LOCKED）+ 全文检索 + JSONB，一库多用减少运维 | — |
| **ORM** | SQLAlchemy 2.0 | 2.0+ | 异步支持、类型安全、Alembic 迁移，AI Agent 生成的 SQL Model 质量高 | Tortoise ORM |
| **数据库迁移** | Alembic | latest | SQLAlchemy 标准搭配，autogenerate + 手动审核 | — |
| **向量数据库** | Qdrant | latest | 自部署、Rust 高性能、过滤能力强、Python SDK 好用 | pgvector（功能弱） |
| **前端** | Next.js | 15 | App Router、Server Components、AI 训练数据覆盖最广（LLM 生成代码质量最高） | Vite+React（需要更多手动配置） |
| **UI 组件** | shadcn/ui | latest | 复制粘贴模式（零运行时依赖）、Tailwind 集成、AI Agent 能精准生成组件代码 | Ant Design（重、AI 支持差） |
| **CSS** | Tailwind CSS | 4 | 实用类优先、AI Agent 生成的样式代码准确率高 | — |
| **LLM 主力** | Claude Sonnet | claude-sonnet-4-6 | 结构化输出稳定（constrained decoding）、中文理解好、Pydantic 原生集成 | GPT-4o（备用） |
| **LLM SDK** | anthropic | latest | 官方 SDK，Pydantic 类型安全，structured output 支持 | litellm（多模型时） |
| **Embedding** | text-embedding-3-small | — | 成本低、质量满足业务需求 | BGE（自部署备选） |
| **定时调度** | APScheduler | 4.x | Python 原生、进程内运行、无额外服务、cron 表达式支持 | ~~n8n~~（已移除） |
| **后台任务** | PostgreSQL + SKIP LOCKED | — | 用 PG 自身做任务队列，不引入 Redis/Celery，初期简单够用 | Celery（规模大时迁移） |
| **容器化** | Docker Compose | v2 | 本地开发和初期部署统一方案 | — |
| **部署平台** | Coolify | latest | 开源自托管 PaaS，git push 即部署，自动 SSL，一键数据库，替代手动运维 Docker | Railway（云托管备选） |
| **测试** | pytest | latest | Python 标准、fixture 机制强大、AI Agent 生成测试代码质量高 | — |
| **CI/CD** | GitHub Actions | — | 与 GitHub 原生集成、免费额度够用 | — |

### 4.2 被移除的组件及理由

| 移除项 | 原文档角色 | 移除理由 | 替代方案 |
|--------|-----------|---------|---------|
| **Redis** | 消息队列 + 缓存 | 一人团队多维护一个有状态服务是负担。PostgreSQL 的 `SELECT FOR UPDATE SKIP LOCKED` 完全能处理当前规模（每天 1000-5000 条信号）的队列需求。缓存需求可用 FastAPI 内存缓存或 PostgreSQL 处理 | PostgreSQL SKIP LOCKED 做队列；内存缓存做热数据 |
| **n8n** | 定时调度 + 工作流 | 引入了 Node.js 异构技术栈；作为"仅定时器"使用是大材小用；与自建 wf.engine 职责重叠；AI Agent 不擅长维护 n8n 流程配置 | APScheduler（Python 进程内调度） |
| **MinIO** | 对象存储 | 当前阶段无大文件存储的强需求。evidence_log 和截图存 PostgreSQL JSONB/bytea 或本地文件系统足够。规模增长后再引入 | 本地文件系统 + PostgreSQL JSONB |
| **Prometheus + Grafana** | 监控 | 两个额外服务的运维成本。初期用 FastAPI 内置日志 + 简单的健康检查 API + Coolify 自带监控即可 | 结构化日志 + `/health` + `/metrics` 端点 + Coolify 面板 |
| **Kafka / RabbitMQ** | 消息系统 | 从未出现在 v2.0 但被暗示为未来迁移目标。当前规模完全不需要 | — |

### 4.3 选型的核心逻辑

**一个原则：每多一个外部服务，就多一种故障模式、多一份运维文档、多一个 AI Agent 需要理解的上下文。** 在一人团队中，组件数量的边际成本极高。

最终基础设施只有 **3 个外部进程**：

```
1. PostgreSQL  — 数据 + 队列 + 全文检索（一库三用）
2. Qdrant      — 向量语义检索（不可替代的专用需求）
3. FastAPI App — 所有业务逻辑（模块化单体）
```

前端（Next.js）作为第 4 个进程，但它是静态产物，运维成本趋近于零。

---

## 第五章 项目结构

### 5.1 仓库结构

```
lumos/
├── .cursor/
│   └── rules/                    # AI Agent 开发规范（关键！）
│       ├── general.mdc           # 通用编码规范
│       ├── backend.mdc           # Python/FastAPI 约定
│       ├── frontend.mdc          # Next.js/shadcn 约定
│       ├── database.mdc          # 数据库/迁移约定
│       └── testing.mdc           # 测试编写约定
├── backend/
│   ├── pyproject.toml            # uv 项目配置
│   ├── uv.lock                   # 锁文件（提交到 git）
│   ├── alembic/
│   │   ├── alembic.ini
│   │   └── versions/             # 数据库迁移文件
│   ├── app/
│   │   ├── main.py               # FastAPI 入口
│   │   ├── config.py             # 配置管理（环境变量）
│   │   ├── database.py           # 数据库连接 + 会话管理
│   │   ├── core/                 # 核心基础设施
│   │   │   ├── auth/             # 认证 + RBAC
│   │   │   │   ├── models.py
│   │   │   │   ├── services.py   # ← 对外接口
│   │   │   │   └── router.py
│   │   │   ├── queue/            # PG 队列实现（SKIP LOCKED）
│   │   │   │   └── services.py
│   │   │   └── scheduler/        # APScheduler 配置
│   │   │       └── services.py
│   │   ├── sense/                # L1 感知层
│   │   │   ├── models.py         # Signal 数据模型
│   │   │   ├── services.py       # ← 对外接口
│   │   │   ├── router.py         # API 路由
│   │   │   └── connectors/       # 各平台采集器
│   │   │       ├── base.py       # BaseConnector 抽象类
│   │   │       ├── taobao.py
│   │   │       ├── jd.py
│   │   │       └── douyin.py
│   │   ├── brain/                # L2 智能层
│   │   │   ├── models.py
│   │   │   ├── services.py       # ← 对外接口
│   │   │   ├── router.py
│   │   │   ├── pipeline.py       # 可配置处理管道
│   │   │   └── processors/       # 各处理步骤
│   │   │       ├── base.py       # BaseProcessor 接口
│   │   │       ├── summarizer.py
│   │   │       ├── classifier.py
│   │   │       ├── sentiment.py
│   │   │       └── grounding.py
│   │   ├── knowledge/            # L3 知识层
│   │   │   ├── models.py
│   │   │   ├── services.py       # ← 对外接口
│   │   │   ├── router.py
│   │   │   └── embedder.py       # Qdrant 向量化
│   │   ├── workflow/             # L4 工作流层
│   │   │   ├── models.py
│   │   │   ├── services.py       # ← 对外接口
│   │   │   ├── router.py
│   │   │   └── state_machine.py
│   │   └── domains/              # L5 业务域层
│   │       ├── customer/
│   │       │   ├── models.py
│   │       │   ├── services.py
│   │       │   ├── router.py
│   │       │   ├── reply_composer.py
│   │       │   └── policy_gate.py
│   │       ├── growth/           # 直播学习 + 社媒运营
│   │       ├── manufacturing/    # 生产管理
│   │       └── pricing/          # 定价
│   └── tests/
│       ├── conftest.py           # pytest fixtures
│       ├── test_sense/
│       ├── test_brain/
│       ├── test_knowledge/
│       ├── test_workflow/
│       └── test_domains/
├── frontend/
│   ├── package.json
│   ├── next.config.ts
│   ├── tailwind.config.ts
│   ├── app/
│   │   ├── layout.tsx            # 根布局（侧边栏 + 顶栏）
│   │   ├── page.tsx              # 仪表盘首页
│   │   ├── (auth)/               # 认证相关页面
│   │   │   ├── login/
│   │   │   └── layout.tsx
│   │   ├── (dashboard)/          # 主应用区域
│   │   │   ├── layout.tsx        # 带侧边栏的布局
│   │   │   ├── customer/         # 客服管理
│   │   │   ├── knowledge/        # 知识库管理
│   │   │   ├── signals/          # 信号监控
│   │   │   ├── tasks/            # 任务队列
│   │   │   └── settings/         # 系统设置
│   │   └── api/                  # API 路由（代理到后端）
│   ├── components/
│   │   ├── ui/                   # shadcn/ui 组件
│   │   └── shared/               # 业务共享组件
│   └── lib/
│       ├── api.ts                # 后端 API 客户端
│       └── utils.ts
├── docker-compose.yml            # 本地开发 + 初期部署
├── docker-compose.prod.yml       # 生产环境覆盖
├── Dockerfile.backend
├── Dockerfile.frontend
└── README.md
```

### 5.2 关键设计：每个模块的 `services.py` 是唯一对外接口

```python
# 例：app/sense/services.py

async def create_crawl_job(db: AsyncSession, config: CrawlJobCreate) -> CrawlJob:
    """创建采集任务"""
    ...

async def trigger_crawl(db: AsyncSession, job_id: UUID) -> list[Signal]:
    """立即执行一次采集"""
    ...

async def get_pending_signals(db: AsyncSession, limit: int = 50) -> list[Signal]:
    """获取待处理的信号（供 Brain 层调用）"""
    ...
```

其他模块只允许 `from app.sense.services import create_crawl_job`，不允许直接导入 `app.sense.models` 中的 ORM Model 或内部函数。

---

## 第六章 数据架构

### 6.1 PostgreSQL 承担三重角色

#### 角色一：关系数据存储（主职）

所有业务数据的权威来源。

#### 角色二：任务队列（替代 Redis Streams）

利用 `SELECT FOR UPDATE SKIP LOCKED` 实现高效任务队列：

```sql
-- 表结构
CREATE TABLE task_queue (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    queue_name  VARCHAR(100) NOT NULL,     -- 'signals.process', 'kb.embed', etc.
    payload     JSONB NOT NULL,
    status      VARCHAR(20) DEFAULT 'pending',  -- pending / processing / done / failed / dead
    priority    INT DEFAULT 0,
    attempts    INT DEFAULT 0,
    max_attempts INT DEFAULT 3,
    scheduled_at TIMESTAMPTZ DEFAULT now(),
    locked_at   TIMESTAMPTZ,
    locked_by   VARCHAR(100),              -- worker 标识
    completed_at TIMESTAMPTZ,
    error_msg   TEXT,
    created_at  TIMESTAMPTZ DEFAULT now(),
    updated_at  TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_task_queue_fetch
    ON task_queue (queue_name, priority DESC, scheduled_at)
    WHERE status = 'pending';

-- 消费端：原子性地获取并锁定一条任务
SELECT * FROM task_queue
WHERE queue_name = $1
  AND status = 'pending'
  AND scheduled_at <= now()
ORDER BY priority DESC, scheduled_at
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

**优势**：
- 与业务数据在同一个事务中操作（写入信号 + 入队处理，要么都成功要么都失败）
- 天然持久化，不怕进程重启
- 不需要额外维护 Redis
- `SKIP LOCKED` 在多 Worker 场景下无竞争

**容量上限**：每秒数百条消息。对于当前场景（每天 1000-5000 条信号）完全够用。

#### 角色三：全文检索

PostgreSQL 内置 `tsvector` + `GIN` 索引，用于知识库的关键词检索（配合 Qdrant 的语义检索形成混合检索）。

### 6.2 核心数据模型

#### users（认证）

```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(255) UNIQUE NOT NULL,
    hashed_pwd  VARCHAR(255) NOT NULL,
    role        VARCHAR(20) NOT NULL DEFAULT 'viewer',  -- admin / approver / viewer
    is_active   BOOLEAN DEFAULT true,
    created_at  TIMESTAMPTZ DEFAULT now()
);
```

#### credentials（平台凭证加密存储）

```sql
CREATE TABLE credentials (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    platform    VARCHAR(50) NOT NULL,     -- taobao / jd / douyin / xiaohongshu
    cred_type   VARCHAR(30) NOT NULL,     -- cookie / api_key / oauth_token
    encrypted_value TEXT NOT NULL,         -- 加密存储
    expires_at  TIMESTAMPTZ,
    is_valid    BOOLEAN DEFAULT true,
    last_used_at TIMESTAMPTZ,
    created_by  UUID REFERENCES users(id),
    created_at  TIMESTAMPTZ DEFAULT now()
);
```

#### crawl_jobs（采集任务配置）

```sql
CREATE TABLE crawl_jobs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(200) NOT NULL,
    connector   VARCHAR(50) NOT NULL,     -- taobao / jd / douyin / ...
    config      JSONB NOT NULL DEFAULT '{}',
    schedule    VARCHAR(50),              -- cron 表达式，NULL 表示仅手动
    is_active   BOOLEAN DEFAULT true,
    last_run_at TIMESTAMPTZ,
    last_status VARCHAR(20),
    created_at  TIMESTAMPTZ DEFAULT now()
);
```

#### signals（统一信号）

```sql
CREATE TABLE signals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crawl_job_id    UUID REFERENCES crawl_jobs(id),
    platform        VARCHAR(50) NOT NULL,
    signal_type     VARCHAR(50) NOT NULL,     -- chat / comment / live_stream / review
    conversation_id VARCHAR(200),             -- 会话聚合 ID
    thread_position INT,
    author_role     VARCHAR(20),              -- customer / agent / system
    raw_content     TEXT NOT NULL,
    metadata        JSONB DEFAULT '{}',       -- 平台特有字段
    content_hash    VARCHAR(64) UNIQUE,       -- 去重
    processing_status VARCHAR(20) DEFAULT 'raw', -- raw / processing / processed / failed
    processed_result JSONB,                   -- Brain 处理后的结构化结果
    created_at      TIMESTAMPTZ DEFAULT now(),
    processed_at    TIMESTAMPTZ
);

CREATE INDEX idx_signals_processing ON signals (processing_status, created_at)
    WHERE processing_status IN ('raw', 'failed');
CREATE INDEX idx_signals_conversation ON signals (conversation_id, thread_position);
```

#### kb_entries（知识条目）

```sql
CREATE TABLE kb_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    domain          VARCHAR(50) NOT NULL,     -- product / service / ops / process
    title           VARCHAR(500) NOT NULL,
    content         TEXT NOT NULL,
    content_tsv     TSVECTOR GENERATED ALWAYS AS (to_tsvector('chinese', content)) STORED,
    version         INT DEFAULT 1,
    status          VARCHAR(20) DEFAULT 'draft', -- draft / active / deprecated / archived
    confidence      FLOAT,                    -- AI 生成时的置信度
    source_signal_ids UUID[],                 -- 来源信号追溯
    qdrant_point_id  VARCHAR(100),            -- Qdrant 中的向量 ID
    embedding_status VARCHAR(20) DEFAULT 'pending', -- pending / done / failed
    superseded_by   UUID REFERENCES kb_entries(id),
    reference_count INT DEFAULT 0,
    last_referenced_at TIMESTAMPTZ,
    tags            TEXT[],
    created_by      UUID REFERENCES users(id),
    updated_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_kb_entries_search ON kb_entries USING GIN (content_tsv);
CREATE INDEX idx_kb_entries_domain ON kb_entries (domain, status);
```

#### kb_entry_versions（知识版本历史）

```sql
CREATE TABLE kb_entry_versions (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entry_id    UUID REFERENCES kb_entries(id) ON DELETE CASCADE,
    version     INT NOT NULL,
    title       VARCHAR(500) NOT NULL,
    content     TEXT NOT NULL,
    changed_by  UUID REFERENCES users(id),
    change_reason TEXT,
    created_at  TIMESTAMPTZ DEFAULT now(),
    UNIQUE (entry_id, version)
);
```

#### tasks（工作流任务）

```sql
CREATE TABLE tasks (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_type   VARCHAR(100) NOT NULL,    -- sense.crawl / brain.process / kb.review / customer.reply
    domain      VARCHAR(50),              -- customer / growth / mfg / ...
    status      VARCHAR(20) DEFAULT 'pending',
    -- pending / running / awaiting_approval / done / failed / cancelled / escalated
    payload     JSONB NOT NULL DEFAULT '{}',
    result      JSONB,
    parent_task_id UUID REFERENCES tasks(id),
    priority    INT DEFAULT 0,
    retry_count INT DEFAULT 0,
    max_retries INT DEFAULT 3,
    deadline_at TIMESTAMPTZ,
    assigned_to UUID REFERENCES users(id),
    created_at  TIMESTAMPTZ DEFAULT now(),
    started_at  TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    updated_at  TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_tasks_status ON tasks (status, priority DESC, created_at);
CREATE INDEX idx_tasks_domain ON tasks (domain, status);
```

#### task_events（任务事件日志）

```sql
CREATE TABLE task_events (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id     UUID REFERENCES tasks(id) ON DELETE CASCADE,
    event_type  VARCHAR(50) NOT NULL,     -- created / started / completed / failed / approved / rejected
    from_status VARCHAR(20),
    to_status   VARCHAR(20),
    actor_id    UUID REFERENCES users(id),
    detail      JSONB DEFAULT '{}',
    created_at  TIMESTAMPTZ DEFAULT now()
);
```

#### evidence_log（AI 处理证据归档）

```sql
CREATE TABLE evidence_log (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id     UUID REFERENCES tasks(id),
    step_name   VARCHAR(100) NOT NULL,    -- summarize / classify / compose_reply / ...
    input_data  JSONB NOT NULL,
    output_data JSONB NOT NULL,
    model_used  VARCHAR(100),             -- claude-sonnet-4-6 / text-embedding-3-small
    tokens_in   INT,
    tokens_out  INT,
    latency_ms  INT,
    created_at  TIMESTAMPTZ DEFAULT now()
);
```

#### sys_config（系统配置）

```sql
CREATE TABLE sys_config (
    key         VARCHAR(200) PRIMARY KEY,
    value       JSONB NOT NULL,
    description TEXT,
    updated_by  UUID REFERENCES users(id),
    updated_at  TIMESTAMPTZ DEFAULT now()
);
```

### 6.3 为什么没有 Redis

| 原文档用 Redis 的场景 | 本版本替代方案 | 理由 |
|---------------------|-------------|------|
| Streams 做信号队列 | `task_queue` 表 + SKIP LOCKED | 事务一致性更好，不丢消息 |
| Streams 做 Consumer Group | Worker 进程 polling `task_queue` | 简单可靠，一人团队可维护 |
| 缓存热数据 | FastAPI 内存缓存（`cachetools`） | 单进程单机，内存缓存足够 |
| Pub/Sub 事件通知 | PostgreSQL LISTEN/NOTIFY | 原生支持，无额外依赖 |

**迁移路径**：当日处理量超过 10,000 条信号或需要多机部署时，引入 Redis 作为缓存和队列。`task_queue` 的接口设计保持不变，只替换底层实现。

---

## 第七章 Brain 层：可配置处理管道

### 7.1 Pipeline-as-Configuration

v2.0 的硬编码四步管道（Summarize → Classify → Sentiment → Entity）改为可配置：

```python
# 管道配置存储在 sys_config 表中
PIPELINE_CONFIGS = {
    "customer_chat": {
        "steps": ["summarize", "classify", "sentiment", "entity_extract", "grounding"],
        "model": "claude-sonnet-4-6",
    },
    "live_stream": {
        "steps": ["summarize", "insight_extract"],
        "model": "claude-sonnet-4-6",
    },
    "social_comment": {
        "steps": ["sentiment", "classify"],
        "model": "claude-sonnet-4-6",
    },
}
```

### 7.2 Processor 接口

```python
from abc import ABC, abstractmethod
from pydantic import BaseModel

class ProcessorInput(BaseModel):
    signal: Signal
    previous_results: dict  # 前面步骤的输出

class ProcessorOutput(BaseModel):
    step_name: str
    result: dict
    evidence: dict  # 原始 LLM 输入输出，用于归档

class BaseProcessor(ABC):
    @abstractmethod
    async def process(self, input: ProcessorInput) -> ProcessorOutput:
        ...
```

### 7.3 Pipeline Runner

```python
async def run_pipeline(signal: Signal, pipeline_name: str, db: AsyncSession):
    config = get_pipeline_config(pipeline_name)
    results = {}

    for step_name in config["steps"]:
        processor = get_processor(step_name)
        output = await processor.process(
            ProcessorInput(signal=signal, previous_results=results)
        )
        results[step_name] = output.result

        # 归档证据
        await save_evidence(db, signal.id, output)

    # 更新信号的处理结果
    signal.processed_result = results
    signal.processing_status = "processed"
    await db.commit()
```

新增业务域只需添加一条管道配置，不修改任何已有代码。

---

## 第八章 Sense 层：统一感知 + 容错

### 8.1 BaseConnector 抽象类

所有采集器继承此类，自动获得重试、限流、熔断能力：

```python
from abc import ABC, abstractmethod
from tenacity import retry, stop_after_attempt, wait_exponential

class BaseConnector(ABC):
    platform: str
    max_retries: int = 3
    rate_limit_per_minute: int = 10

    @abstractmethod
    async def fetch(self, config: dict) -> list[RawSignal]:
        """子类实现具体采集逻辑"""
        ...

    async def execute(self, config: dict) -> list[Signal]:
        """统一执行入口：限流 → 重试 → 标准化"""
        await self._check_rate_limit()
        try:
            raw_signals = await self._fetch_with_retry(config)
            return [self._normalize(s) for s in raw_signals]
        except ConnectorError as e:
            await self._handle_failure(e)
            return []

    @retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=8))
    async def _fetch_with_retry(self, config: dict) -> list[RawSignal]:
        return await self.fetch(config)
```

### 8.2 定时调度（APScheduler）

```python
from apscheduler.schedulers.asyncio import AsyncIOScheduler

scheduler = AsyncIOScheduler()

async def setup_schedules(db: AsyncSession):
    jobs = await get_active_crawl_jobs(db)
    for job in jobs:
        scheduler.add_job(
            execute_crawl_job,
            trigger=CronTrigger.from_crontab(job.schedule),
            args=[job.id],
            id=str(job.id),
            replace_existing=True,
        )
    scheduler.start()
```

APScheduler 在 FastAPI 进程内运行，不需要额外服务。

---

## 第九章 .cursor/rules — AI Agent 开发规范

这是本架构中**最独特也最重要**的部分。`.cursor/rules/` 目录中的规则文件直接决定了 AI Agent 的代码产出质量。因为人不审查代码，AI Agent 的行为规范就是代码质量的唯一保障。

### 9.1 general.mdc

```markdown
# LUMOS 项目通用规范

## 项目概述
LUMOS 是一个 AI Native 商业运营系统，采用模块化单体架构。
后端 Python + FastAPI，前端 Next.js 15 + shadcn/ui。

## 开发模式
- 项目负责人不是程序员，所有代码由你（AI Agent）独立编写
- 你的代码不会被人逐行审查，但会通过 CI 自动检查和人的业务验收来验证
- 因此你必须：写清晰的代码、写充分的测试、确保 CI 通过后再提交
- 如果你不确定业务意图，在代码中用合理的默认值实现，并在显眼位置留下 TODO 标记

## 自动化要求
- 每次完成编码后，必须同时编写对应的测试
- 提交前必须本地运行 `ruff check && ruff format --check && pytest` 并确保通过
- 数据库变更必须通过 Alembic migration，不手动改数据库
- 所有系统错误必须转化为用户可理解的中文提示（Admin 界面使用者不懂技术）

## 代码风格
- Python 使用 ruff 格式化和检查
- TypeScript 使用 ESLint + Prettier
- 所有函数必须有类型注解（Python type hints / TypeScript types）
- 使用 Pydantic v2 做数据验证，不手写验证逻辑

## 模块边界规则
- 每个模块通过 services.py 暴露公开接口，其他模块只能调用 services.py 中的函数
- 不允许跨模块直接导入 ORM models
- 不允许在 Domain 层（app/domains/）直接调用 LLM API，必须通过 Brain 层
- 不允许在 Domain 层直接写入 kb_entries 表，必须通过 Knowledge 层 services

## 错误处理
- 使用自定义异常类，不要 raise 裸 Exception
- FastAPI 路由层统一捕获异常，返回标准 JSON 错误响应
- 错误消息必须包含两层：技术详情（写入日志）+ 用户友好消息（返回给前端）
- 外部 API 调用必须有超时设置和重试

## Git 规范
- 每个原子任务一个 commit
- commit message 格式：`[MODULE] 简短描述`，如 `[sense] implement taobao connector`
- CI 通过后再 push，不要提交明知 CI 会失败的代码
```

### 9.2 backend.mdc

```markdown
# 后端开发规范

## 技术栈
- Python 3.12+ / FastAPI / SQLAlchemy 2.0 (async) / Alembic / Pydantic v2
- 包管理：uv（不要使用 pip 或 poetry）
- 代码质量：ruff（替代 flake8/black/isort）

## 文件结构约定
每个模块包含：
- models.py — SQLAlchemy ORM 模型 + Pydantic schema
- services.py — 业务逻辑（唯一对外接口）
- router.py — FastAPI 路由定义
- 其他内部文件按需创建

## 数据库约定
- 使用 async session：`from app.database import get_db`
- 所有表必须有 id (UUID), created_at, updated_at
- 使用 Alembic autogenerate 生成迁移，人工审核后提交
- JSONB 字段用于灵活 schema，但核心字段必须有独立列

## API 约定
- 路由前缀：/api/v1/{module}/
- 分页：使用 limit + offset 参数
- 响应格式：{ data: ..., total: N } 或 { error: ..., detail: ... }
- 认证：除 /auth/login 和 /health 外所有路由需要 JWT

## 任务队列约定
- 使用 app.core.queue.services 中的函数入队和消费
- 不直接写 SQL 操作 task_queue 表
- 后台 Worker 通过 `poll_and_process()` 循环消费

## LLM 调用约定
- 所有 LLM 调用通过 app.brain 模块
- 使用 Pydantic 模型定义结构化输出 schema
- 每次调用记录 evidence_log（输入、输出、model、tokens、latency）
- 设置合理的 timeout（默认 30s）和 retry（最多 2 次）
```

### 9.3 frontend.mdc

```markdown
# 前端开发规范

## 技术栈
- Next.js 15 (App Router) / TypeScript / Tailwind CSS 4 / shadcn/ui

## 组件约定
- UI 基础组件使用 shadcn/ui（在 components/ui/ 下）
- 业务组件放在 components/shared/ 或对应路由目录下
- Server Components 优先，只在需要交互时使用 "use client"

## 数据获取
- Server Components 中直接 fetch 后端 API
- Client Components 使用 SWR 或 fetch + useState
- API 基础 URL 通过环境变量配置

## 页面结构
- 所有管理页面在 app/(dashboard)/ 下
- 使用 layout.tsx 实现统一侧边栏
- 每个功能模块一个路由目录

## 样式
- 使用 Tailwind CSS utility classes
- 不写自定义 CSS，除非 Tailwind 无法实现
- 深色模式通过 next-themes 实现
```

### 9.4 testing.mdc

```markdown
# 测试编写规范

## 框架
- 后端：pytest + pytest-asyncio + httpx (AsyncClient)
- 前端：暂不要求（优先保证后端测试覆盖）

## 测试分类
- 单元测试：测试 services.py 中的函数，mock 数据库和外部 API
- 集成测试：测试 API 路由，使用测试数据库
- 端到端测试：关键业务流程的完整链路测试（使用 mock LLM）

## 测试数据
- 使用 tests/conftest.py 中的 fixtures 创建测试数据
- 每个测试使用独立事务，测试结束后回滚
- LLM 调用在测试中使用 mock，不调用真实 API

## 覆盖要求
- core/ 和 workflow/ 模块：核心函数 80%+ 覆盖
- sense/ 和 brain/ 模块：主要流程有测试
- domains/ 模块：关键业务流程有集成测试
```

---

## 第十章 部署架构

### 10.1 开发环境

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: lumos
      POSTGRES_USER: lumos
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U lumos"]
      interval: 5s
      timeout: 3s
      retries: 5

  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage

  backend:
    build:
      context: .
      dockerfile: Dockerfile.backend
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql+asyncpg://lumos:${DB_PASSWORD}@db:5432/lumos
      QDRANT_URL: http://qdrant:6333
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy

  frontend:
    build:
      context: .
      dockerfile: Dockerfile.frontend
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:8000
    depends_on:
      - backend

volumes:
  pgdata:
  qdrant_data:
```

4 个容器。没有 Redis，没有 n8n，没有 MinIO，没有 Prometheus，没有 Grafana。

### 10.2 生产部署（Coolify）

Coolify 安装在一台 VPS 上（推荐 4 核 8GB 起步），提供：

- **git push 自动部署**：连接 GitHub，push 到 main 自动构建和部署
- **自动 SSL**：Let's Encrypt 证书自动管理
- **一键数据库**：PostgreSQL 和 Qdrant 通过 Coolify 面板一键创建
- **基础监控**：CPU/内存/磁盘使用率，容器状态
- **环境变量管理**：通过 Web 界面管理 secrets

部署流程：
```
开发者 push 代码 → GitHub → Coolify 自动拉取 → 构建 Docker 镜像 → 滚动更新
```

一个人完全可以管理。不需要 K8s。

### 10.3 扩展路径

| 阶段 | 触发条件 | 动作 |
|------|---------|------|
| 当前 | — | 单机 Docker Compose / Coolify |
| 阶段二 | 日处理 >10K 信号 或需要 Worker 分离 | 引入 Redis 做缓存和队列，Worker 拆为独立进程 |
| 阶段三 | 需要高可用 | PG 主从复制 + 多实例 FastAPI + Nginx 负载均衡 |
| 阶段四 | 团队 >3 人 | 考虑拆分为 2-3 个服务（Sense、Brain、API），引入 K8s |

---

## 第十一章 原子任务清单（自然语言版）

### 11.1 任务卡说明

以下任务卡遵循第一章的开发原则：
- **业务目标**用自然语言描述，给人看的
- **完成标准**用可观察的结果描述，人可以验收的
- **技术上下文**给 AI Agent 看的，人不需要理解

### 11.2 Batch 0 — 搭地基（Day 1-3）

---

**INFRA-001：给 AI Agent 立规矩**

业务目标：创建一套规范文件，让 AI Agent 在后续所有开发中自动遵守统一的代码风格和项目约定。这些文件不是给人看的，是给 AI 看的。

完成标准：
- `.cursor/rules/` 目录下有 5 个规范文件
- 内容覆盖：通用规范、后端约定、前端约定、数据库约定、测试约定
- 参照本文档第九章的内容编写

技术上下文：输出 `.cursor/rules/*.mdc` 文件，参见第九章

---

**INFRA-002：搭建本地运行环境**

业务目标：用一个命令就能把整个系统的开发环境启动起来（数据库、向量搜索引擎、后端、前端），不需要手动安装任何东西。

完成标准：
- 运行 `docker compose up` 后，所有服务正常启动
- 有一个 `.env.example` 文件告诉人需要填哪些配置（API 密钥等）
- 数据库和向量库的数据在重启后不会丢失

技术上下文：docker-compose.yml 包含 PostgreSQL 16 + Qdrant + 后端 + 前端，含健康检查。参见第十章

---

**INFRA-003：搭建后端项目骨架**

业务目标：创建后端项目的基本结构，后续所有后端功能都在这个结构里添加。就像盖楼先打地基立框架。

完成标准：
- 后端可以启动，访问 `/health` 返回正常
- 项目目录结构清晰，每个文件夹的用途一目了然
- 代码格式检查工具已配置，写出不规范的代码会自动报错

技术上下文：uv init + FastAPI 骨架 + ruff 配置 + Dockerfile，结构参见第五章

---

**INFRA-004：建数据库的第一批表**

业务目标：在数据库中创建最基础的几张表：用户信息、平台登录凭证、系统配置、任务队列。后续所有功能的数据都往这些表或新建的表里存。

完成标准：
- 数据库迁移脚本可以正常执行
- 表结构正确建立
- 有验证脚本确认表已创建

技术上下文：Alembic migration，建 users / credentials / sys_config / task_queue 表，字段参见第六章

---

**INFRA-005：实现内部任务队列**

业务目标：系统内部很多事情需要排队处理（比如采集完数据要排队等 AI 分析）。这个任务就是做一个"排队系统"，让各种任务有序执行，失败了能自动重试。

完成标准：
- 可以往队列里放任务
- 可以从队列里取任务来处理
- 任务处理完可以标记完成或失败
- 失败的任务会自动重试（最多 3 次）
- 有对应的测试确保以上功能正常

技术上下文：基于 PostgreSQL SKIP LOCKED 实现，输出 `app/core/queue/services.py`，参见第六章 6.1 节

---

**INFRA-006：实现用户登录和权限管理**

业务目标：系统需要登录才能使用。不同的人有不同的权限：管理员能操作一切，审批人能审批知识条目和回复，普通用户只能查看。平台的登录凭证（淘宝 Cookie 等）要加密存储。

完成标准：
- 有注册和登录接口
- 登录后拿到令牌，后续请求带令牌才能访问
- 未登录访问接口会被拒绝
- 有管理员/审批人/查看者三种角色
- 平台凭证加密存储在数据库中
- 有测试覆盖

技术上下文：JWT + RBAC + 凭证加密，输出 `app/core/auth/`

---

**INFRA-007：搭建前端项目骨架**

业务目标：创建管理后台的前端框架。包含基本的页面布局（侧边栏导航 + 顶部栏）、登录页面、和后端的连接。

完成标准：
- 前端可以启动，浏览器打开能看到登录页
- 有侧边栏导航的基本布局
- 整体风格现代、美观
- 能正常调用后端接口

技术上下文：Next.js 15 + App Router + shadcn/ui + Tailwind CSS 4，结构参见第五章

---

**INFRA-008：搭建自动化质量检查**

业务目标：每次代码提交到 GitHub 后，系统自动检查代码格式是否规范、测试是否通过。如果检查不通过就阻止合并。这样保证代码质量不依赖人来检查。

完成标准：
- GitHub 上有自动运行的检查流水线
- 流水线包含：代码格式检查 + 测试运行
- 写了一个故意有问题的代码能被检测出来

技术上下文：pytest + conftest.py（测试数据库 fixture）+ GitHub Actions CI（ruff check + pytest）

---

### 11.3 Batch 1 — 任务管理引擎（Day 4-6）

---

**WF-001：建任务管理相关的数据库表**

业务目标：系统中每个自动化动作（采集、AI 分析、生成回复等）都是一个"任务"。需要建表来记录每个任务的状态、每次状态变化、以及 AI 的工作证据。

完成标准：
- 数据库迁移正常执行
- 有任务表、任务事件表、证据记录表

技术上下文：tasks / task_events / evidence_log 表，字段参见第六章

---

**WF-002：实现创建任务的功能**

业务目标：系统各处需要创建任务（比如"处理这条客服对话"、"审批这条知识"），需要一个统一的入口来创建任务并让它排队等待处理。

完成标准：
- 有 API 可以创建任务
- 创建时自动记录"任务已创建"事件
- 任务会自动进入处理队列
- 有测试覆盖

技术上下文：输出 `app/workflow/services.py`

---

**WF-003：实现任务状态流转**

业务目标：任务有生命周期：等待 → 执行中 → 完成/失败。有些任务还需要人审批。需要确保状态只能按规定的顺序变化（比如不能从"完成"跳到"执行中"）。

完成标准：
- 任务状态可以正确流转：等待 → 执行中 → 完成/失败/等待审批/取消
- 非法的状态变化会被拒绝
- 每次状态变化都有记录
- 有测试覆盖所有状态转换路径

技术上下文：输出 `app/workflow/state_machine.py`

---

**WF-004：实现超时自动升级**

业务目标：如果一个任务执行太久没完成（比如审批超过 24 小时没人处理），系统要自动标记它为"需要关注"并发出通知。

完成标准：
- 系统定时检查是否有超时任务
- 超时的任务自动标记为升级状态
- 升级事件被记录

技术上下文：APScheduler 定时检查，输出 `app/workflow/services.py` 中 SLA 相关功能

---

**WF-005：实现审批功能**

业务目标：知识条目和客服回复在正式生效前需要人审批。需要提供"看待审批列表"和"批准/拒绝"的功能。

完成标准：
- 有接口获取所有待审批的任务列表
- 有接口批准或拒绝一个任务
- 批准/拒绝后任务状态正确更新
- 有测试覆盖

技术上下文：输出 `app/workflow/router.py`

---

**WF-006：实现 AI 工作记录**

业务目标：AI 每次处理数据时，需要自动保存它的输入和输出作为证据。这样出了问题可以追溯 AI 当时看到了什么、做了什么判断。

完成标准：
- AI 处理函数加上记录功能后，自动保存输入输出到数据库
- 记录包含：输入数据、输出结果、用了哪个 AI 模型、耗时
- 有测试覆盖

技术上下文：装饰器模式，输出 `app/workflow/evidence.py`

---

### 11.4 Batch 2 — 数据采集（Day 7-9）

---

**SENSE-001：建采集相关的数据库表和数据模型**

业务目标：需要建表来存储采集回来的数据（信号），以及采集任务的配置信息。

完成标准：
- 数据库迁移正常执行
- 信号表能存储不同平台、不同类型的数据
- 有对应的数据模型定义

技术上下文：signals / crawl_jobs 表 + Pydantic models，字段参见第六章

---

**SENSE-002：实现采集器的通用底座**

业务目标：不同平台（淘宝、京东、抖音）的采集器有很多相似的逻辑：失败重试、控制频率、出错处理。做一个通用底座，以后每接入一个新平台只需要写采集逻辑，不用重复写这些通用部分。

完成标准：
- 有一个通用底座，新的采集器可以基于它快速开发
- 自动重试：失败后间隔递增地重试最多 3 次
- 自动限速：每分钟不超过配置的请求次数
- 出错时记录清晰的错误信息
- 有测试覆盖

技术上下文：输出 `app/sense/connectors/base.py`，BaseConnector 抽象类

---

**SENSE-003：实现定时采集调度**

业务目标：系统需要按照预设的时间表自动触发采集（比如"每天早上 8 点采集淘宝对话"），也需要支持手动点按钮立即采集一次。

完成标准：
- 系统启动时自动加载所有采集任务的时间表
- 到时间自动触发采集
- 支持手动触发某个采集任务
- 有测试覆盖

技术上下文：APScheduler 集成，输出 `app/sense/services.py`

---

**SENSE-004：实现淘宝客服对话采集（先做模拟版）**

业务目标：从淘宝店铺拉取客服和顾客的聊天记录。因为真实对接淘宝有不确定性（Cookie 过期、反爬等），先做一个模拟版验证整个流程跑通，再对接真实淘宝。

完成标准：
- 模拟版能产出格式正确的客服对话数据
- 对话数据包含：顾客说了什么、客服回了什么、关于哪个商品、什么时间
- 有切换到真实模式的机制（通过配置切换）
- 有测试覆盖

技术上下文：输出 `app/sense/connectors/taobao.py`，先 Mock 再对接真实 API

---

**SENSE-005：实现数据标准化**

业务目标：不同平台采集回来的原始数据格式各不相同。需要把它们统一成系统内部的标准格式，存入数据库，并排队等待 AI 处理。

完成标准：
- 不同平台的原始数据都能转换为统一格式
- 转换后的数据正确存入数据库
- 同时放入处理队列等待 AI 分析
- 重复数据能被识别并跳过
- 有测试覆盖

技术上下文：输出 `app/sense/services.py`，基于 content_hash 去重

---

**SENSE-006：实现采集管理接口**

业务目标：管理后台需要能查看采集到的数据列表、手动触发采集、查看采集统计（今天采了多少、成功率等）。

完成标准：
- 有分页查询信号列表的接口
- 有手动触发采集的接口
- 有查看采集统计的接口
- 有测试覆盖

技术上下文：输出 `app/sense/router.py`

---

### 11.5 Batch 3 — AI 智能处理（Day 10-12）

---

**BRAIN-001：实现可配置的 AI 处理流水线**

业务目标：采集到的数据需要经过 AI 分析。不同类型的数据需要不同的分析步骤（客服对话要做摘要+分类+情感分析，社媒评论可能只需要情感分析）。需要一个灵活的流水线，能按配置决定走哪些分析步骤。

完成标准：
- 从队列中自动取出待处理的信号
- 根据信号类型查找对应的处理配置
- 按配置的步骤依次调用 AI 处理
- 每一步的输入输出都自动记录（证据归档）
- 有测试覆盖（用模拟的 AI 调用）

技术上下文：输出 `app/brain/pipeline.py`，参见第七章 Pipeline-as-Configuration

---

**BRAIN-002：实现对话摘要功能**

业务目标：客服对话通常很长，AI 需要把它总结成几句话：这个顾客问了什么问题、情绪如何、问题解决了没有。

完成标准：
- 输入一段客服对话，输出结构化的摘要（主题、问题类型、顾客情绪、是否解决）
- 摘要结果格式固定，方便后续处理
- 有测试覆盖（用模拟的 AI 响应）

技术上下文：Claude 结构化输出 + Pydantic schema，输出 `app/brain/processors/summarizer.py`

---

**BRAIN-003：实现问题分类功能**

业务目标：AI 自动给每个客服问题打标签：是退款问题、物流问题、产品质量问题、还是咨询问题等。方便后续统计和处理。

完成标准：
- 能对处理过的信号进行分类
- 分类结果包含：类别名称 + 置信度
- 有测试覆盖

技术上下文：输出 `app/brain/processors/classifier.py`

---

**BRAIN-004：实现商品关联功能**

业务目标：客服对话中提到的商品，AI 要能识别出来并关联到我们知识库中的具体商品。如果 AI 不确定是哪个商品，标记为"需人工确认"。

完成标准：
- 能从对话中识别商品关键词
- 能匹配到知识库中的商品
- 匹配结果带置信度，低置信度的标记需人工确认
- 有测试覆盖

技术上下文：输出 `app/brain/processors/grounding.py`

---

**BRAIN-005：实现知识提炼功能**

业务目标：从处理过的客服对话中，AI 提炼出可以写入知识库的内容。比如"顾客经常问这个产品能不能机洗 → 可以提炼为 FAQ：Q: 能机洗吗？A: ..."

完成标准：
- 能从处理结果中提炼出知识条目草稿
- 草稿包含：标题、内容、来源信号、置信度
- 有测试覆盖

技术上下文：输出 `app/brain/processors/insight_extractor.py`

---

**BRAIN-006：实现后台处理工人**

业务目标：需要一个后台持续运行的处理器，不断从队列中取出待处理的信号，交给 AI 流水线处理，处理完把结果存回数据库。如果处理反复失败的信号，放入"死信区"不再重试。

完成标准：
- 后台持续运行，自动消费待处理信号
- 处理成功的信号状态更新为"已处理"
- 处理失败超过 3 次的信号进入死信区
- 系统启动时自动开始工作
- 有测试覆盖

技术上下文：输出 `app/brain/worker.py`

---

### 11.6 Batch 4 — 知识库（Day 13-15）

---

**KB-001：建知识库相关的数据库表**

业务目标：知识库需要存储知识条目及其历史版本。每次修改都保留旧版本，可以对比和回滚。

完成标准：
- 数据库迁移正常执行
- 知识条目表和版本历史表正确建立

技术上下文：kb_entries / kb_entry_versions 表，字段参见第六章

---

**KB-002：实现知识写入 + 审批流程**

业务目标：AI 提炼出的知识条目先以"草稿"状态写入知识库，同时创建一个审批任务。人在管理后台审批通过后，条目才变为"生效"状态。

完成标准：
- AI 提炼的草稿能写入知识库
- 写入同时自动创建审批任务
- 审批通过后条目变为生效状态
- 有测试覆盖

技术上下文：输出 `app/knowledge/services.py`，联动 workflow 审批

---

**KB-003：实现知识条目的语义搜索**

业务目标：知识条目写入后要能被"语义搜索"——也就是说，搜"衣服掉色了怎么办"能找到标题是"褪色问题处理方案"的条目，不需要关键词精确匹配。

完成标准：
- 条目生效时自动生成语义向量并存入向量库
- 如果向量生成失败，标记为待重试，不影响条目保存
- 有测试覆盖

技术上下文：调用 Embedding API + 存入 Qdrant，输出 `app/knowledge/embedder.py`

---

**KB-004：实现知识库搜索接口**

业务目标：提供一个搜索接口，同时用"语义搜索"和"关键词搜索"查找知识，把两种结果合并返回最相关的条目。

完成标准：
- 搜索接口同时使用向量搜索和关键词搜索
- 结果按相关度排序
- 支持按领域过滤（产品知识、客服知识等）
- 有测试覆盖

技术上下文：Qdrant 向量 Top-K + PostgreSQL 全文检索，输出到 `app/knowledge/`

---

**KB-005：实现知识库增删改查 + 版本管理**

业务目标：在管理后台能浏览、新增、编辑知识条目。每次编辑自动保存历史版本，可以查看修改记录和回滚到旧版本。

完成标准：
- 知识条目的增删改查接口完整
- 编辑时自动创建新版本，保留旧版本
- 可以查看版本历史
- 可以回滚到某个旧版本
- 有测试覆盖

技术上下文：输出 `app/knowledge/router.py`

---

### 11.7 Batch 5 — 客服闭环 + 管理后台（Day 16-20）

---

**CUST-001：实现自动回复生成**

业务目标：当客服对话被分析完后，系统自动从知识库中找到相关知识，结合对话上下文，用 AI 生成一份回复草稿。回复中标注引用了哪条知识（让审批人知道回复依据）。

完成标准：
- 给定一段对话和相关知识，能生成高质量的回复草稿
- 回复标注了引用来源和置信度
- 有测试覆盖（用模拟的 AI）

技术上下文：输出 `app/domains/customer/reply_composer.py`

---

**CUST-002：实现回复合规检查**

业务目标：AI 生成的回复在发出前要过一道合规检查：不能承诺虚假优惠、不能泄露内部价格策略、不能有不当用语。不合规的回复自动打回重新生成。

完成标准：
- 有一套可配置的合规规则
- 回复经过检查后标注"通过"或"不通过"
- 不通过的回复附带原因说明
- 有测试覆盖

技术上下文：输出 `app/domains/customer/policy_gate.py`

---

**CUST-003：实现回复发送（先做模拟版）**

业务目标：审批通过的回复要发送回电商平台。和采集一样，先做模拟版验证流程，后续再对接真实平台。

完成标准：
- 审批通过的回复能触发发送动作
- 模拟版记录"本应发送到哪个平台的哪个对话"
- 发送结果（成功/失败）记录在案
- 有测试覆盖

技术上下文：输出 `app/domains/customer/dispatcher.py`

---

**UI-001：管理后台首页 — 今日概览仪表盘**

业务目标：打开管理后台能一眼看到今天的系统运行状态：采集了多少数据、AI 处理了多少、有多少等待审批、知识库新增了多少条。

完成标准：
- 首页有清晰的数据卡片展示今日统计
- 有简单的图表展示近期趋势
- 数据实时从后端获取
- 页面美观、加载快

技术上下文：输出 `frontend/app/(dashboard)/page.tsx`

---

**UI-002：审批队列页面**

业务目标：审批人打开这个页面，能看到所有等待审批的内容（AI 生成的知识条目草稿、AI 生成的回复草稿），可以逐条查看并批准或拒绝。

完成标准：
- 列表展示所有待审批项
- 点击可以查看详情（AI 的原始分析、生成的内容、引用来源）
- 可以一键批准或拒绝（拒绝需填写理由）
- 审批后列表自动刷新

技术上下文：输出 `frontend/app/(dashboard)/approvals/`

---

**UI-003：知识库管理页面**

业务目标：在这个页面可以浏览和管理所有知识条目，支持搜索（输入关键词或问题自然语言搜索）、查看条目详情、编辑条目、查看修改历史。

完成标准：
- 知识条目列表，支持按领域筛选和搜索
- 点击条目查看详情
- 可以编辑条目内容
- 可以查看版本历史和对比不同版本
- 页面美观、操作流畅

技术上下文：输出 `frontend/app/(dashboard)/knowledge/`

---

**UI-004：信号监控页面**

业务目标：查看数据采集的运行状态。能看到每个采集任务的最近执行情况、成功/失败统计、最新采集到的数据列表。如果某个采集出了问题（比如 Cookie 过期），能在这里看到明确的提示。

完成标准：
- 展示所有采集任务及其状态
- 展示最新的信号数据列表
- 错误用中文友好提示（"淘宝采集失败：Cookie 已过期"而不是技术错误码）
- 有简单的统计图表

技术上下文：输出 `frontend/app/(dashboard)/signals/`

---

**CUST-004：完整流程的自动化测试**

业务目标：做一次完整的自动化测试，模拟从数据采集到回复发送的全过程。确保各个环节串起来没有问题。这个测试以后每次代码变更都会自动运行，防止改出新问题。

完成标准：
- 用模拟数据走完全流程：采集 → AI 处理 → 知识提炼 → 审批 → 回复生成 → 发送
- 全部使用模拟的 AI 调用（不花真实 API 费用）
- 测试能在 CI 中自动运行
- 测试通过

技术上下文：输出 `tests/test_e2e/`

---

## 第十二章 成功标准与决策点

### 12.1 Phase 1 成功标准（Week 3 末）

人的验收方式：打开系统，按以下清单逐项检查。

| # | 验收项（人做的事情） | 预期结果 |
|---|---------------------|---------|
| 1 | 在终端运行一条命令启动系统 | 系统正常运行，浏览器可以打开管理后台 |
| 2 | 用账号登录管理后台 | 登录成功，看到仪表盘 |
| 3 | 在管理后台点击"立即采集" | 系统开始采集（模拟数据），采集完成后信号列表出现新数据 |
| 4 | 等几秒后刷新页面 | 采集到的数据被 AI 自动处理，处理状态变为"已完成" |
| 5 | 打开审批队列 | 看到 AI 从对话中提炼出的知识条目草稿等待审批 |
| 6 | 审批通过几条知识 | 知识条目状态变为"生效" |
| 7 | 在知识库搜索页输入一个问题 | 能搜索到刚审批通过的相关知识 |
| 8 | 查看系统为某条对话生成的回复草稿 | 回复内容合理，引用了知识库中的知识 |
| 9 | 代码提交后 GitHub 自动检查 | 检查通过（绿色对勾）|

### 12.2 需要人做的事（决策点）

| 什么时候 | 人需要做什么 | 怎么做 | 不做的后果 |
|---------|------------|--------|-----------|
| 项目开始前 | 准备一台服务器 | 购买一台 4核8GB 的云服务器（阿里云/腾讯云/DigitalOcean 均可） | 无法部署上线 |
| 项目开始前 | 提供 AI 服务的密钥 | 在 Anthropic 官网注册获取 API Key；在 OpenAI 官网注册获取 API Key | AI 处理功能无法工作 |
| 第 3 天 | 确认电商平台的对接方式 | 告知 AI Agent：淘宝/京东等平台是用官方开放 API 还是用浏览器登录的方式 | 采集功能方向可能做错 |
| 第 10 天 | 看一眼 AI 处理的结果样本 | 打开管理后台，看 AI 对模拟对话的分析结果是否合理 | AI 可能一直在产出不符合业务预期的结果 |
| 第 15 天 | 整体验收 | 按照上面的成功标准清单逐项检查 | 带着问题进入下一阶段 |

---

## 附录 A：v2.0 → v3.0 变更追踪

| 变更项 | v2.0 | v3.0 | 理由 |
|--------|------|------|------|
| **开发者定位** | 未明确（暗示专业程序员） | 非程序员，用自然语言描述需求 | 人负责业务方向，AI 负责编码 |
| **任务卡格式** | 技术规格描述 | 自然语言描述（业务目标 + 完成标准 + 技术上下文） | 人看业务目标验收，AI 看技术上下文实现 |
| **开发自动化** | 部分自动化 | 全链路自动化（编码→测试→检查→部署），人只做验收 | 一人团队无法兼顾编码和质量检查 |
| 架构形态 | 隐含微服务 | 明确模块化单体 | 一人团队无法运维微服务 |
| 外部服务数 | 7 个（PG+Redis+Qdrant+MinIO+n8n+Prometheus+Grafana） | 3 个（PG+Qdrant+App） | 最小化运维负担 |
| 消息队列 | Redis Streams | PostgreSQL SKIP LOCKED | 事务一致性 + 少一个服务 |
| 定时调度 | n8n | APScheduler（进程内） | 技术栈统一 + 少一个服务 |
| 对象存储 | MinIO | 本地文件系统 + PG JSONB | 初期无大文件需求 |
| 监控 | Prometheus + Grafana | 结构化日志 + /health + Coolify | 初期够用，后续按需引入 |
| 包管理器 | pip/poetry（未明确） | uv | 2026 Python 标准 |
| 代码质量 | 未定义 | ruff | 2026 Python 标准 |
| 前端版本 | Next.js 14 | Next.js 15 | 当前最新稳定版 |
| AI Agent 规范 | 无 | .cursor/rules/ 完整定义 | 开发过程是 AI 无人值守的，规范决定产出质量 |
| 部署方式 | Docker Compose → K8s | Docker Compose → Coolify | 一人团队不需要 K8s |
| 认证 | 缺失 | JWT + RBAC + 凭证加密 | 从 Day 1 就必须有 |
| 测试 | 缺失 | pytest + CI + 覆盖率要求 | 无人值守开发的质量保障 |
| Brain 管道 | 硬编码四步 | Pipeline-as-Configuration | 支持多业务域差异化处理 |
| 估时 | 1x（乐观） | 2x（含测试和调试） | 更现实的规划 |
| **错误信息** | 技术日志 | 面向非技术用户的中文友好提示 | 使用者不是程序员 |
| **验收方式** | 代码审查 | 打开系统看效果 + 按清单检查 | 验收者不看代码 |

---

*LUMOS v3.0 · 一人 + AI，从零到产品。*
