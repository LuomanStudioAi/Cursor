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
3. **一人团队的含义**：一个人类负责产品方向、业务决策、最终验收。所有编码、测试、部署由 AI Agent 在 Cursor 中完成。

### 这个修正对架构的影响

| 维度 | 影响 |
|------|------|
| 基础设施复杂度 | 必须最小化。一个人无法同时运维 PostgreSQL + Redis + Qdrant + MinIO + n8n + Prometheus + Grafana 七个服务 |
| 技术栈统一性 | 必须单语言主导。AI Agent 在单一技术栈内的产出质量远高于跨栈开发 |
| 代码可理解性 | 必须对 AI Agent 友好。清晰的目录结构、强类型、完整的 Pydantic 模型、详细的 .cursor/rules |
| 调试成本 | 组件越少越好。每多一个外部依赖，就多一类故障排查路径 |
| 部署方式 | 必须极简。`git push` 即部署，不需要人手动操作 |

---

## 第一章 架构核心决策（不变）

v2.0 文档中以下洞察经审查确认正确，本版本继承：

1. **三元能力模型**：Sense（感知）→ Knowledge（知识）→ Execute（执行）是所有业务需求的底层抽象
2. **统一感知层**：所有外部数据采集共用一套 Signal 管道，不在各业务域中重复实现
3. **分层解耦原则**：底层越稳定、上层越易变，业务变化不影响底层
4. **旧系统包裹策略**：Strangler Fig Pattern，包裹而非替换

以下内容从第二章开始全部重新推导。

---

## 第二章 架构形态：模块化单体

### 2.1 为什么不是微服务

v2.0 文档暗示了微服务架构（各层独立部署、Redis Streams 做进程间通信）。对于一人 + AI Agent 团队，这是过度设计：

| 微服务代价 | 一人团队承受能力 |
|-----------|----------------|
| 每个服务独立部署、监控、日志 | 无法同时运维 5+ 个服务 |
| 服务间网络调用需要处理超时/重试/熔断 | 复杂度换来的弹性此阶段用不到 |
| 分布式事务和一致性 | 一个人调试分布式 bug 极其痛苦 |
| Docker 编排 + 服务发现 | 日常运维开销吞噬开发时间 |

### 2.2 模块化单体（Modular Monolith）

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

### 2.3 模块间边界规则

虽然在同一个进程内，但模块间遵守严格边界：

| 规则 | 说明 |
|------|------|
| 模块通过 Service 层暴露接口 | 不允许直接 import 其他模块的内部函数或 ORM Model |
| 每个模块有自己的 `services.py` | 这是模块唯一的对外 API，其他模块只能调用这里的函数 |
| 数据库表归属明确 | 每张表归属一个模块，其他模块不能直接 SQL 查询该表，必须通过 Service |
| 未来拆分路径 | 如果某个模块需要独立部署，将 Service 层函数替换为 HTTP 调用即可 |

### 2.4 为什么这对 AI Agent 更友好

- AI Agent 处理单个仓库比多个仓库高效得多
- 函数调用比 HTTP 调用更容易编写正确的代码
- 类型检查器（mypy/pyright）可以跨模块检查类型一致性
- 重构时 AI Agent 可以通过全局搜索确认影响范围

---

## 第三章 技术选型（2026 最佳实践）

### 3.1 选型总表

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

### 3.2 被移除的组件及理由

| 移除项 | 原文档角色 | 移除理由 | 替代方案 |
|--------|-----------|---------|---------|
| **Redis** | 消息队列 + 缓存 | 一人团队多维护一个有状态服务是负担。PostgreSQL 的 `SELECT FOR UPDATE SKIP LOCKED` 完全能处理当前规模（每天 1000-5000 条信号）的队列需求。缓存需求可用 FastAPI 内存缓存或 PostgreSQL 处理 | PostgreSQL SKIP LOCKED 做队列；内存缓存做热数据 |
| **n8n** | 定时调度 + 工作流 | 引入了 Node.js 异构技术栈；作为"仅定时器"使用是大材小用；与自建 wf.engine 职责重叠；AI Agent 不擅长维护 n8n 流程配置 | APScheduler（Python 进程内调度） |
| **MinIO** | 对象存储 | 当前阶段无大文件存储的强需求。evidence_log 和截图存 PostgreSQL JSONB/bytea 或本地文件系统足够。规模增长后再引入 | 本地文件系统 + PostgreSQL JSONB |
| **Prometheus + Grafana** | 监控 | 两个额外服务的运维成本。初期用 FastAPI 内置日志 + 简单的健康检查 API + Coolify 自带监控即可 | 结构化日志 + `/health` + `/metrics` 端点 + Coolify 面板 |
| **Kafka / RabbitMQ** | 消息系统 | 从未出现在 v2.0 但被暗示为未来迁移目标。当前规模完全不需要 | — |

### 3.3 选型的核心逻辑

**一个原则：每多一个外部服务，就多一种故障模式、多一份运维文档、多一个 AI Agent 需要理解的上下文。** 在一人团队中，组件数量的边际成本极高。

最终基础设施只有 **3 个外部进程**：

```
1. PostgreSQL  — 数据 + 队列 + 全文检索（一库三用）
2. Qdrant      — 向量语义检索（不可替代的专用需求）
3. FastAPI App — 所有业务逻辑（模块化单体）
```

前端（Next.js）作为第 4 个进程，但它是静态产物，运维成本趋近于零。

---

## 第四章 项目结构

### 4.1 仓库结构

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

### 4.2 关键设计：每个模块的 `services.py` 是唯一对外接口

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

## 第五章 数据架构

### 5.1 PostgreSQL 承担三重角色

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

### 5.2 核心数据模型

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

### 5.3 为什么没有 Redis

| 原文档用 Redis 的场景 | 本版本替代方案 | 理由 |
|---------------------|-------------|------|
| Streams 做信号队列 | `task_queue` 表 + SKIP LOCKED | 事务一致性更好，不丢消息 |
| Streams 做 Consumer Group | Worker 进程 polling `task_queue` | 简单可靠，一人团队可维护 |
| 缓存热数据 | FastAPI 内存缓存（`cachetools`） | 单进程单机，内存缓存足够 |
| Pub/Sub 事件通知 | PostgreSQL LISTEN/NOTIFY | 原生支持，无额外依赖 |

**迁移路径**：当日处理量超过 10,000 条信号或需要多机部署时，引入 Redis 作为缓存和队列。`task_queue` 的接口设计保持不变，只替换底层实现。

---

## 第六章 Brain 层：可配置处理管道

### 6.1 Pipeline-as-Configuration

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

### 6.2 Processor 接口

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

### 6.3 Pipeline Runner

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

## 第七章 Sense 层：统一感知 + 容错

### 7.1 BaseConnector 抽象类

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

### 7.2 定时调度（APScheduler）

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

## 第八章 .cursor/rules — AI Agent 开发规范

这是本架构中**最独特也最重要**的部分。`.cursor/rules/` 目录中的规则文件直接决定了 AI Agent 的代码产出质量。

### 8.1 general.mdc

```markdown
# LUMOS 项目通用规范

## 项目概述
LUMOS 是一个 AI Native 商业运营系统，采用模块化单体架构。
后端 Python + FastAPI，前端 Next.js 15 + shadcn/ui。
所有代码由 AI Agent 编写，人类负责验收。

## 代码风格
- Python 使用 ruff 格式化和检查，提交前必须通过 `ruff check && ruff format --check`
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
- 外部 API 调用必须有超时设置和重试

## Git 规范
- 每个原子任务一个 commit
- commit message 格式：`[MODULE] 简短描述`，如 `[sense] implement taobao connector`
```

### 8.2 backend.mdc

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

### 8.3 frontend.mdc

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

### 8.4 testing.mdc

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

## 第九章 部署架构

### 9.1 开发环境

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

### 9.2 生产部署（Coolify）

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

### 9.3 扩展路径

| 阶段 | 触发条件 | 动作 |
|------|---------|------|
| 当前 | — | 单机 Docker Compose / Coolify |
| 阶段二 | 日处理 >10K 信号 或需要 Worker 分离 | 引入 Redis 做缓存和队列，Worker 拆为独立进程 |
| 阶段三 | 需要高可用 | PG 主从复制 + 多实例 FastAPI + Nginx 负载均衡 |
| 阶段四 | 团队 >3 人 | 考虑拆分为 2-3 个服务（Sense、Brain、API），引入 K8s |

---

## 第十章 修正后的原子任务清单

### 10.1 总览变化

| 维度 | v2.0 | v3.0 | 变化理由 |
|------|------|------|---------|
| Batch 0 任务数 | 6 | 8 | 新增认证、测试框架、.cursor/rules |
| 总任务数 | 35 | 38 | 精简了部分重复任务，新增了必要基础设施 |
| 估时基准 | 乘以 1x | 乘以 2x | 含测试、调试、集成时间 |
| 技术栈 | 7 个外部服务 | 3 个外部服务 | 大幅简化 |
| 最大变化 | — | 移除 Redis/n8n 相关任务，新增 PG 队列和 APScheduler 任务 | — |

### 10.2 Batch 0 — 基础设施 + AI Agent 配置（Day 1-3）

| Task ID | 任务标题 | 输出物 | 估时 |
|---------|---------|--------|------|
| INFRA-001 | 创建 .cursor/rules/ 目录，编写 general.mdc / backend.mdc / frontend.mdc / database.mdc / testing.mdc | .cursor/rules/*.mdc | 2h |
| INFRA-002 | 编写 docker-compose.yml：PostgreSQL 16 + Qdrant + 后端占位 + 前端占位，含健康检查 | docker-compose.yml + .env.example | 2h |
| INFRA-003 | 初始化 Python 后端项目：uv init + FastAPI 骨架 + 目录结构 + ruff 配置 + Dockerfile | backend/ 项目骨架 | 3h |
| INFRA-004 | 初始化 PostgreSQL + Alembic：数据库连接 + 第一个 migration（users / credentials / sys_config / task_queue） | alembic/ + 迁移文件 | 3h |
| INFRA-005 | 实现 PG 任务队列：enqueue() / dequeue() / complete() / fail() / retry() 函数，基于 SKIP LOCKED | app/core/queue/services.py + 测试 | 3h |
| INFRA-006 | 实现认证模块：JWT 登录 / 注册 / RBAC 中间件 / 凭证加密存储 | app/core/auth/ + 测试 | 4h |
| INFRA-007 | 初始化 Next.js 15 项目：App Router + shadcn/ui + 基础布局 + 登录页 + API 代理 | frontend/ 项目骨架 | 3h |
| INFRA-008 | 配置 pytest + GitHub Actions CI：测试数据库 fixture + ruff check + 测试运行 | tests/conftest.py + .github/workflows/ci.yml | 2h |

### 10.3 Batch 1 — 工作流引擎（Day 4-6）

| Task ID | 任务标题 | 输出物 | 估时 |
|---------|---------|--------|------|
| WF-001 | 创建 tasks / task_events / evidence_log 表迁移 | alembic migration | 2h |
| WF-002 | 实现 TaskCreator：创建任务 + 入队 + 记录事件 | app/workflow/services.py | 3h |
| WF-003 | 实现 StateMachine：状态转换（含 CANCELLED）+ 校验 + 事件记录 | app/workflow/state_machine.py + 测试 | 3h |
| WF-004 | 实现 SLA Watcher：APScheduler 定时检查超时任务 + 触发升级 + 通知 | app/workflow/services.py (sla 部分) | 2h |
| WF-005 | 实现审批 API：GET 待审批列表 / POST approve / POST reject | app/workflow/router.py + 测试 | 3h |
| WF-006 | 实现 Evidence 装饰器：自动记录函数输入输出到 evidence_log | app/workflow/evidence.py + 测试 | 2h |

### 10.4 Batch 2 — 感知层（Day 7-9）

| Task ID | 任务标题 | 输出物 | 估时 |
|---------|---------|--------|------|
| SENSE-001 | 创建 signals / crawl_jobs 表迁移 + Pydantic models | alembic migration + app/sense/models.py | 2h |
| SENSE-002 | 实现 BaseConnector 抽象类：内置 retry + rate limit + 异常处理 | app/sense/connectors/base.py + 测试 | 3h |
| SENSE-003 | 实现 CrawlScheduler：APScheduler 集成 + 手动触发支持 | app/sense/services.py (调度部分) | 3h |
| SENSE-004 | 实现淘宝 Connector（先做 Mock 版，再对接真实 API）| app/sense/connectors/taobao.py + 测试 | 4h |
| SENSE-005 | 实现 SignalNormalizer：原始数据 → Signal 标准格式 → 入库 + 入队 | app/sense/services.py (标准化部分) | 2h |
| SENSE-006 | 实现 Sense API：GET /signals + POST /jobs/trigger + GET /stats | app/sense/router.py + 测试 | 2h |

### 10.5 Batch 3 — AI 处理层（Day 10-12）

| Task ID | 任务标题 | 输出物 | 估时 |
|---------|---------|--------|------|
| BRAIN-001 | 实现 PipelineRunner：从 task_queue 消费信号 + 按配置执行处理步骤链 | app/brain/pipeline.py + 测试 | 4h |
| BRAIN-002 | 实现 Summarizer Processor：Claude 结构化输出 + Pydantic schema | app/brain/processors/summarizer.py + prompt | 3h |
| BRAIN-003 | 实现 Classifier Processor：分类标注 + 结构化输出 | app/brain/processors/classifier.py | 3h |
| BRAIN-004 | 实现 Grounding Processor：信号内容 → SKU 匹配 | app/brain/processors/grounding.py | 3h |
| BRAIN-005 | 实现 InsightExtractor Processor：提炼知识条目草稿 | app/brain/processors/insight_extractor.py | 3h |
| BRAIN-006 | 实现 Brain Worker：后台循环消费 + 处理 + 结果写入 + Dead Letter 处理 | app/brain/worker.py + 测试 | 3h |

### 10.6 Batch 4 — 知识库（Day 13-15）

| Task ID | 任务标题 | 输出物 | 估时 |
|---------|---------|--------|------|
| KB-001 | 创建 kb_entries / kb_entry_versions 表迁移 | alembic migration | 2h |
| KB-002 | 实现 KB Writer：接收草稿 → 写入 DRAFT → 创建审批任务 | app/knowledge/services.py | 3h |
| KB-003 | 实现 Qdrant 集成：条目 ACTIVE 时生成 embedding + 存入 Qdrant | app/knowledge/embedder.py + 测试 | 3h |
| KB-004 | 实现混合检索 API：Qdrant 向量 Top-K + PG 全文检索 + 结果融合 | app/knowledge/services.py (检索) + router.py | 3h |
| KB-005 | 实现 KB CRUD API + 版本历史 + 回滚 | app/knowledge/router.py + 测试 | 3h |

### 10.7 Batch 5 — 客服闭环 + Admin UI（Day 16-20）

| Task ID | 任务标题 | 输出物 | 估时 |
|---------|---------|--------|------|
| CUST-001 | 实现 ReplyComposer：KB 检索 + 上下文 + Claude 生成回复草稿 | app/domains/customer/reply_composer.py | 4h |
| CUST-002 | 实现 PolicyGate：合规检查规则引擎 | app/domains/customer/policy_gate.py | 3h |
| CUST-003 | 实现 ReplyDispatcher：审批通过后回填平台（先 Mock） | app/domains/customer/dispatcher.py | 3h |
| UI-001 | Admin 仪表盘首页：今日采集/处理/审批统计 | frontend/app/(dashboard)/page.tsx | 4h |
| UI-002 | 审批队列页面：知识条目审批 + 回复审批 | frontend/app/(dashboard)/approvals/ | 4h |
| UI-003 | 知识库管理页面：浏览/搜索/编辑/版本历史 | frontend/app/(dashboard)/knowledge/ | 4h |
| UI-004 | 信号监控页面：采集状态/处理进度/错误统计 | frontend/app/(dashboard)/signals/ | 3h |
| CUST-004 | 端到端集成测试：Mock 数据 → 采集 → 处理 → 知识 → 回复全流程 | tests/test_e2e/ | 4h |

---

## 第十一章 成功标准与决策点

### 11.1 Phase 1 成功标准（Week 3 末）

| 指标 | 目标 |
|------|------|
| `docker compose up` 一命令启动全栈 | 通过 |
| 可手动触发采集任务，信号入库 | 通过 |
| 信号自动经过 Brain 处理，产出结构化结果 | 通过 |
| 处理结果自动生成知识条目草稿，进入审批队列 | 通过 |
| 在 Admin 界面可以审批知识条目 | 通过 |
| 知识库可以语义检索 | 通过 |
| 可以基于知识库生成客服回复草稿 | 通过 |
| CI 流水线通过（ruff + pytest） | 通过 |

### 11.2 需要人确认的决策点

| 时间 | 决策项 | 影响 |
|------|--------|------|
| Day 0 | 确认部署目标服务器（推荐 4核8GB VPS） | 影响 Coolify 安装 |
| Day 0 | 提供 Anthropic API Key 和 OpenAI API Key | 影响 Brain 和 Knowledge 模块开发 |
| Day 3 | 确认淘宝/京东等平台的对接方式（官方 API or Cookie） | 影响 Sense Connector 实现 |
| Day 10 | 审查 Signal 数据模型和 Pipeline 配置 | 影响 Brain 处理质量 |
| Day 15 | P0 功能 Demo 验收 | 决定是否进入 Phase 2 |

---

## 附录 A：v2.0 → v3.0 变更追踪

| 变更项 | v2.0 | v3.0 | 理由 |
|--------|------|------|------|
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

---

*LUMOS v3.0 · 一人 + AI，从零到产品。*
