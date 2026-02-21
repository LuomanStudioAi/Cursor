# LUMOS 系统架构文档 — 专业架构师审查报告

**审查版本**: v1.0  
**审查对象**: LUMOS 系统架构重新分析报告 v2.0  
**审查视角**: 专业系统架构师 — 可落地性、完整性、风险识别  
**后续文档**: 基于本审查和前提修正，已产出 [ARCHITECTURE_V3.md](./ARCHITECTURE_V3.md) — 修正版架构设计  

---

## 总体评价

该文档在需求抽象和分层设计上展现了扎实的架构思维。从第一性原理出发将五组需求收敛为三个核心能力（Sense / Knowledge / Execute）是正确且有价值的。分层架构的稳定性梯度设计（底层越稳定、上层越易变）符合经典架构原则。

但文档存在**七个结构性缺陷**和**若干执行层风险**，如果不在开发启动前解决，将导致返工或架构腐化。以下逐一展开。

---

## 一、肯定的部分（做得好的地方）

### 1.1 需求抽象质量高

将五组表面不同的业务需求（客服、直播、社媒、运营、生产）归纳为 Sense-Knowledge-Execute 三元模型，这是本文档最有价值的产出。这个抽象避免了"一个需求一个系统"的常见错误，为后续扩展打下了正确基础。

### 1.2 统一感知层是关键正确决策

将所有外部数据采集统一到 Sense 层，通过标准化 Signal 模型解耦数据源和消费方，是解决重复建设问题的正确方案。这比在每个 Domain 中各自实现采集器要好一个数量级。

### 1.3 防腐化规则明确

第六章 6.3 节的"不允许做的事"清单非常有价值。这类负面清单在实际开发中比正面规范更容易被遵守和检查。建议将其提升为架构决策记录（ADR）并纳入 Code Review 检查项。

### 1.4 旧系统融合策略务实

"包裹而非替换"的四阶段策略是处理遗留系统的教科书级做法（Strangler Fig Pattern）。将其列为最高风险项并要求优先审计，说明作者有实际工程经验。

### 1.5 原子任务拆分粒度合理

第五章的任务拆分粒度对 AI Agent 执行是适当的。每个任务有明确的输入、输出、路径定义，可独立执行。

---

## 二、结构性缺陷（必须在开发前解决）

### 缺陷 1：缺少身份认证与权限控制层

**严重程度**: 致命  
**现状**: 文档从 L0（基础设施）直接跳到 L1（感知），没有任何关于认证（Authentication）、授权（Authorization）、多租户隔离的设计。  
**影响**: 一个处理客户对话数据、平台凭证（Cookie/API Key）、商业竞争情报的系统，没有安全层是不可接受的。  

**建议**:
- 在 L0 和 L1 之间增加 **L0.5 Auth 层**，职责包括：
  - 用户认证（JWT / Session）
  - 基于角色的权限控制（RBAC）：至少区分管理员、审批人、只读用户
  - API Key 管理（用于平台凭证的加密存储和访问控制）
  - 操作审计日志（谁在什么时候做了什么操作）
- INFRA-002 中提到了 `users` 表，但没有任何配套设计，这张表目前是空壳
- 新增原子任务：**AUTH-001** 至 **AUTH-003**，覆盖认证中间件、RBAC 模型、凭证加密存储

### 缺陷 2：数据一致性模型缺失

**严重程度**: 高  
**现状**: 系统同时使用 PostgreSQL（主库）、Redis Streams（消息队列）、Qdrant（向量库）、MinIO（对象存储），但文档没有定义跨存储的一致性保证。  
**典型故障场景**:
- KB Writer 写入 PostgreSQL 成功，但 Qdrant embedding 生成失败 → 知识条目存在但无法被语义检索
- Signal 写入 PostgreSQL 成功，但 Redis Stream 投递失败 → 信号被记录但不会被 Brain 消费
- 审批状态在 wf.engine 中更新，但 KB entry status 更新失败 → 状态不一致

**建议**:
- 定义明确的一致性策略：对于 PostgreSQL + Redis 的双写，采用 **Transactional Outbox Pattern**（先写 DB，通过 Outbox 表异步投递到 Redis），而非直接双写
- 对于 PostgreSQL + Qdrant 的同步，采用**最终一致性 + 补偿任务**：embedding 失败时标记为 `EMBEDDING_PENDING`，由后台 Worker 定期重试
- 新增原子任务：**INFRA-007** — 实现 Outbox Pattern 基础组件

### 缺陷 3：事件契约未形式化

**严重程度**: 高  
**现状**: Redis Streams 中的消息（`signals.raw`、`signals.processed`、`tasks.queue`）没有定义正式的 Schema 契约和版本策略。  
**影响**: 当 Signal 结构需要增加字段时（这在多平台采集场景中必然发生），消费方可能因不兼容而崩溃。没有 Dead Letter Queue 设计意味着处理失败的消息会丢失。  

**建议**:
- 定义 **Event Schema Registry**：每个 Stream 的消息格式使用 Pydantic 模型定义，写入时强制校验
- 采用**向后兼容**的演进策略：只允许添加可选字段，不允许删除或修改现有字段
- 为每个 Stream 配置 **Dead Letter Stream**（如 `signals.raw.dlq`），处理失败的消息转入 DLQ 而非丢失
- 定义 **Consumer Group 管理策略**：PENDING 消息的超时 claim 机制、idle consumer 检测

### 缺陷 4：Brain 层处理管道过于僵化

**严重程度**: 中高  
**现状**: brain.nlp 定义了固定的四步管道（Summarize → Classify → Sentiment → Entity Extract），但不同业务域对信号的处理需求不同：
- 客服对话需要：摘要 + 分类 + 情感 + 实体提取（完整管道）
- 直播内容需要：知识提取 + 竞品对比（不同的管道）
- 社媒评论需要：情感分析 + 舆情分类（部分管道）

**影响**: 如果管道是硬编码的，增加新业务域要么强制走不需要的处理步骤（浪费 LLM 调用成本），要么绕开 Brain 层自建处理逻辑（违反 6.3 节规则）。  

**建议**:
- 将 Brain 层重构为 **Pipeline-as-Configuration** 模式：每个信号类型可以配置自己的处理步骤链
- 定义 `ProcessingPipeline` 模型：`{signal_type: "customer_chat", steps: ["summarize", "classify", "sentiment", "entity_extract"]}`
- 每个步骤（Summarizer、Classifier 等）实现统一的 `Processor` 接口，Pipeline Runner 按配置依次调用
- 这样新增业务域只需定义一个新 Pipeline 配置，无需修改 Brain 代码

### 缺陷 5：n8n 与 wf.engine 的职责边界模糊

**严重程度**: 中  
**现状**: n8n 被定位为"调度器"，但 n8n 本身就是一个完整的工作流引擎。同时系统又自建了 wf.engine。两者的边界没有明确定义。  
**影响**: 开发过程中会不断纠结"这个流程放 n8n 还是 wf.engine"，最终导致流程分散在两个系统中，无法统一监控和审计。  

**建议**: 明确划分：
- **n8n** = 纯外部触发器（Cron 定时任务、Webhook 接收），只负责"什么时候启动"
- **wf.engine** = 内部状态管理，负责"启动后怎么运转"
- 规则：n8n 触发后必须调用 wf.engine 的 `POST /api/tasks` 创建任务，后续所有状态流转在 wf.engine 内完成
- n8n 中不允许包含任何业务判断逻辑或状态管理
- 将此边界写入 ADR 并在 Code Review 中检查

### 缺陷 6：外部集成的容错设计缺失

**严重程度**: 中高  
**现状**: 系统重度依赖外部平台（淘宝、京东、抖音、小红书），但没有定义系统性的容错策略。仅 BRAIN-002 提到了 "retry 和 rate limit 处理"。  
**影响**: 外部平台 API 变更、Cookie 过期、IP 被封、限流是日常事件。没有统一容错会导致各 Connector 各自实现不一致的重试逻辑，故障时难以排查。  

**建议**:
- 在 Sense 层定义统一的 **ConnectorResilience** 中间件：
  - **Circuit Breaker**：连续失败 N 次后熔断，避免雪崩
  - **Exponential Backoff Retry**：统一重试策略（1s → 2s → 4s → 8s → 放弃）
  - **Rate Limiter**：按平台配置请求频率上限
  - **Credential Rotation Alert**：Cookie 过期时自动通知运维，而非静默失败
- 新增原子任务：**SENSE-000** — 实现 BaseConnector 抽象类，内置 Circuit Breaker + Retry + Rate Limit

### 缺陷 7：监控与可观测性没有落实到任务

**严重程度**: 中  
**现状**: 第七章提到 Grafana + Prometheus，第八章定义了 6 个健康指标，但第五章的原子任务中完全没有监控相关任务。  
**影响**: 监控是"最容易被推迟、最不应该被推迟"的基础设施。如果不在 Batch 0 就内建，后续所有排障都靠猜。  

**建议**:
- 在 Batch 0 新增：
  - **INFRA-007**: 部署 Prometheus + Grafana 容器，FastAPI 集成 prometheus-fastapi-instrumentator
  - **INFRA-008**: 定义结构化日志格式（JSON），配置日志聚合（最简方案：Loki + Grafana）
- 每个后续模块的原子任务中增加"暴露关键指标"子项：
  - sense.core：采集成功率、各平台耗时
  - brain.nlp：处理成功率、LLM 调用延迟、token 用量
  - wf.engine：各状态任务数量、SLA 超时率

---

## 三、执行层风险与建议

### 风险 1：时间估算严重偏乐观

**现状**: 所有原子任务的估时之和约为 60 小时（Batch 0-5），对应 14 个工作日。这意味着平均每天完成 4+ 小时的净产出编码。  
**问题**: 这没有包含：
- 环境搭建和调试时间（Docker 网络问题、依赖冲突等）
- 外部平台对接的不确定性（文档不全、API 行为不一致、反爬机制）
- 集成联调时间（模块间接口对齐往往是最耗时的部分）
- Code Review 和修改时间
- 需求澄清的等待时间（文档列出了 5 个决策点，任何一个延迟都会阻塞）

**建议**: 
- 将估时乘以 **2.5-3x** 作为实际规划基准
- Phase 1（最小可用）的合理预期是 **3-4 周**而非 2 周
- 识别关键路径：INFRA → WF → SENSE → BRAIN → KB → CUST 是串行依赖链，任何一环延迟都直接影响最终交付

### 风险 2：淘宝 Connector 的技术可行性未验证

**现状**: SENSE-003 描述为"使用 Cookie 认证拉取客服聊天记录"，估时 3 小时。  
**问题**: 淘宝的客服系统（千牛）有成熟的反爬机制。Cookie 的有效期通常很短（数小时到一天），且频繁请求会触发验证码或封号。这不是一个 3 小时能完成的任务，而是一个**需要持续维护的对抗性工程**。  

**建议**:
- 优先调研淘宝开放平台的官方 API（如淘宝客服 API）是否满足需求
- 如果必须用 Cookie + RPA 方式，需要额外设计：
  - Cookie 自动刷新机制
  - 请求频率的保守限制（建议每分钟不超过 2 次）
  - 失败后的人工介入流程（通知运维重新登录获取 Cookie）
- 将 SENSE-003 的估时调整为 **8-12 小时**，并标记为**高不确定性任务**

### 风险 3：测试策略缺失

**现状**: 仅 CUST-006 提到集成测试，没有任何单元测试、契约测试、E2E 测试的规划。  
**影响**: 没有测试的系统无法安全重构，而这个系统的核心价值之一就是"底层稳定、上层快速变化"。没有测试，底层无法保证稳定。  

**建议**:
- 每个模块的原子任务应包含对应的测试任务（或在任务定义中明确要求含测试）
- 定义最低测试要求：
  - L1-L4（底层）：核心函数 80%+ 单元测试覆盖
  - L5（业务域）：关键流程有集成测试
  - 全链路：至少有一个 Mock E2E 测试
- 在 Batch 0 增加：**INFRA-009** — 配置 pytest 框架 + 测试数据工厂 + CI Pipeline

### 风险 4：知识库"只增不改"的假设不成立

**现状**: 第 2.2 节将 Knowledge 层标记为"极稳定 · 只增不改"。  
**问题**: 在实际业务中，知识条目需要：
- **修正**：AI 生成的条目可能有错误，审批通过后仍可能需要修改
- **合并**：多条信号可能产出重复或相似的条目，需要合并去重
- **废弃**：产品下架、政策变更时，相关知识需要标记过期
- **冲突解决**：两个信号对同一个问题产出了矛盾的回答

**建议**:
- 将知识层的定位从"只增不改"调整为"版本化管理 + 生命周期管理"
- 增加知识条目状态：`DRAFT → ACTIVE → DEPRECATED → ARCHIVED`
- 增加条目关联机制：`supersedes`（取代）、`related_to`（关联）、`conflicts_with`（冲突）
- 增加定期的知识库健康检查任务（检测过期条目、重复条目、低引用条目）

---

## 四、数据模型审查

### 4.1 Signal 模型需要补充的字段

文档定义：`Signal {id, source, type, raw_content, normalized, ts}`

缺少的关键字段：

| 字段 | 类型 | 必要性 | 理由 |
|------|------|--------|------|
| `platform` | enum | 必须 | 与 source 不同，source 是采集任务 ID，platform 是淘宝/京东等 |
| `conversation_id` | string | 必须 | 客服对话有上下文，单条消息无意义，必须按会话聚合 |
| `thread_position` | int | 推荐 | 会话中消息的顺序 |
| `author_role` | enum | 必须 | 区分客户消息 vs 客服消息，AI 处理逻辑完全不同 |
| `processing_status` | enum | 必须 | RAW / PROCESSING / PROCESSED / FAILED，用于追踪处理进度 |
| `metadata` | jsonb | 推荐 | 各平台特有的字段（如订单号、商品链接）以 JSON 存储 |
| `hash` | string | 推荐 | 内容哈希，用于去重（避免重复采集同一条对话） |

### 4.2 Task 模型需要补充的字段

文档定义了状态机 `PENDING → RUNNING → [AWAITING_APPROVAL] → DONE | FAILED → ESCALATED`

需要补充：

| 字段 | 类型 | 理由 |
|------|------|------|
| `domain` | enum | 区分任务归属的业务域，用于隔离和统计 |
| `parent_task_id` | uuid | 支持任务拆分为子任务（如一次采集触发多个处理任务） |
| `retry_count` | int | 当前重试次数，用于实现最大重试限制 |
| `max_retries` | int | 最大允许重试次数 |
| `scheduled_at` | timestamp | 计划执行时间（支持延迟任务） |
| `deadline_at` | timestamp | SLA 截止时间（而非仅在配置中定义） |
| `priority` | int | 任务优先级，高优先级任务优先被消费 |

### 4.3 KBEntry 模型审查

文档定义：`KBEntry {id, domain, title, content, version, status, embedding_id, created_at}`

需要补充：

| 字段 | 类型 | 理由 |
|------|------|------|
| `source_signal_ids` | array | 追溯这条知识是从哪些信号提炼而来（可审计性） |
| `confidence` | float | AI 生成时的置信度，低置信度条目优先人工审核 |
| `last_referenced_at` | timestamp | 最近一次被检索引用的时间（用于识别"冷知识"） |
| `reference_count` | int | 被引用次数（用于评估知识价值） |
| `superseded_by` | uuid | 如果被更新版本取代，指向新版本 |
| `tags` | array | 标签（文档提到了 kb_tags 表，但 KBEntry 模型中没有关联） |
| `updated_by` | uuid | 最后修改人（人工编辑还是 AI 自动更新） |

---

## 五、架构补充建议

### 5.1 建议增加：API Gateway 层

当前架构中，前端直接访问各模块的 API。建议增加 API Gateway（可以是 Nginx 或 FastAPI 的统一路由层），职责：
- 统一的认证/授权检查点
- 请求限流
- 请求日志
- API 版本管理（`/api/v1/...`）
- 跨域处理

### 5.2 建议增加：Configuration Service

文档中多处提到"可配置"（SLA 配置、Pipeline 配置、通知配置），但没有定义配置的存储和管理方式。建议：
- 创建统一的 `sys_config` 表，按 namespace 管理配置
- 提供 Admin 界面的配置管理页面
- 配置变更记录审计日志
- 关键配置变更需要审批

### 5.3 建议增加：数据生命周期管理

系统每天处理大量信号数据和 LLM 调用记录。文档没有提到数据保留策略：
- `signals` 表保留多久？如果保留全部，几个月后数据量会成为性能问题
- `evidence_log`（AI 输入输出记录）可能非常大，需要定期归档
- Redis Streams 的消息保留策略（MAXLEN 或 MINID）

建议定义分层保留策略：
- 热数据（30 天内）：PostgreSQL 主表
- 温数据（30-180 天）：归档表或压缩存储
- 冷数据（180 天以上）：MinIO 归档（如果有合规要求）或删除

### 5.4 建议增加：灰度发布与特性开关

文档中 Phase 1 的成功标准之一是"在真实环境开始小流量使用"。但没有定义如何实现小流量：
- 建议引入特性开关（Feature Flag）机制
- 客服回复自动发送功能的上线顺序：全人工审批 → 高置信度自动发送+低置信度人审 → 全自动+抽样人审
- 新平台接入时先小范围验证再全量开启

---

## 六、对原子任务清单的具体修正建议

### 6.1 Batch 0 需要新增的任务

| Task ID | 任务标题 | 理由 |
|---------|---------|------|
| INFRA-007 | 部署 Prometheus + Grafana，FastAPI 集成指标暴露 | 监控不能后补 |
| INFRA-008 | 结构化日志配置（JSON 格式 + Loki 收集） | 排障基础 |
| INFRA-009 | 配置 pytest + 测试数据工厂 + GitHub Actions CI | 质量保障基础 |
| AUTH-001 | 实现 JWT 认证中间件 + 用户登录 API | 安全基础 |
| AUTH-002 | 实现 RBAC 权限模型（admin/approver/viewer） | 权限控制 |
| AUTH-003 | 实现凭证加密存储（平台 Cookie/API Key） | 数据安全 |

### 6.2 Batch 1 需要调整的任务

- **WF-002 补充**：TaskCreator 需要支持 `parent_task_id` 和 `priority` 参数
- **WF-003 补充**：StateMachine 需要增加 `CANCELLED` 状态（审批拒绝时使用）和 `RETRYING` 状态
- **WF-004 补充**：SLAWatcher 需要定义 Escalation 的具体动作（目前只说"触发事件"，但事件由谁消费、做什么动作没有定义）

### 6.3 Batch 2 需要前置的任务

- 在 SENSE-001 之前增加 **SENSE-000**：实现 `BaseConnector` 抽象类，内置 Circuit Breaker、Retry、Rate Limiter，所有 Connector 必须继承
- **SENSE-003 重估**：淘宝 Connector 估时从 3h 调整为 8-12h，并标记为需要先验证技术可行性的 Spike 任务

### 6.4 Batch 3 需要调整的任务

- **BRAIN-001 补充**：Consumer 需要实现 Dead Letter Queue 处理逻辑，处理失败 3 次的消息转入 DLQ
- **BRAIN-002 ~ BRAIN-005 重构**：不应硬编码四个独立的处理器，而应实现 Pipeline Runner + 可配置的处理步骤，每个处理器实现统一的 `Processor` 接口

### 6.5 跨批次缺失的任务

| Task ID | 任务标题 | 批次 | 理由 |
|---------|---------|------|------|
| INFRA-010 | 实现 Transactional Outbox Pattern | Batch 0 | 解决跨存储一致性 |
| KB-006 | 知识条目去重与合并工具 | Batch 4 | 避免重复条目堆积 |
| KB-007 | 知识库健康检查定时任务 | Batch 4 | 检测过期/重复/低价值条目 |
| OPS-001 | 系统管理后台 — 配置管理页面 | Batch 5 | 让运维人员能修改系统配置 |

---

## 七、技术选型审查

### 7.1 认同的选型

| 选型 | 评价 |
|------|------|
| Python + FastAPI | 正确。AI 生态 + 异步能力 + 开发效率，是当前场景最优解 |
| PostgreSQL 16 | 正确。JSONB + 全文检索 + 可靠性，无可挑剔 |
| Qdrant | 正确。自部署、Rust 性能、过滤能力强，适合团队自控场景 |
| Docker Compose → K8s | 正确。初期快速启动，验证后再迁移 |

### 7.2 需要讨论的选型

| 选型 | 疑虑 | 建议 |
|------|------|------|
| Redis Streams 作为消息主干 | Redis Streams 的持久性保证弱于专用消息队列。如果 Redis 实例重启且未配置 AOF 持久化，未消费的消息会丢失。对于业务关键信号（客服对话），这可能不可接受。 | 确保 Redis 配置 AOF 持久化（`appendonly yes`）。或者考虑将关键信号先写入 PostgreSQL（Outbox Pattern），再由 Worker 投递到 Redis Stream。长期看，如果信号量增长到每天 10K+，需要评估迁移到 Kafka/Pulsar 的时间点。 |
| n8n 作为调度器 | n8n 是一个完整的工作流自动化平台，仅用作定时触发器是大材小用。且 n8n 的 Node.js 运行时与系统的 Python 技术栈不一致，调试时需要同时理解两套生态。 | 如果仅需要 Cron 调度，考虑使用 APScheduler（Python 原生）或 Celery Beat，保持技术栈一致性。如果确实需要 n8n 的可视化编排能力和 100+ 连接器，则保留但严格限制其职责范围。 |
| Next.js 14 | SSR 对于内部管理后台意义有限。管理后台通常是认证后的纯 CSR 应用，SSR 增加了部署复杂度（需要 Node.js 运行时）而收益不大。 | 如果团队熟悉 Next.js 则保留（开发体验好于纯 React）。否则考虑 Vite + React，更轻量。 |
| MinIO | 正确选择，但需要确认存储需求。当前架构中明确需要对象存储的场景仅有 evidence_log 中的截图和 LLM 原始输出归档。如果数据量不大，直接存 PostgreSQL 的 `bytea` 或 JSONB 也可以。 | 保留 MinIO，但延迟启用。先用 PostgreSQL JSONB 存储 evidence，当数据量超过阈值时再迁移到 MinIO。 |

### 7.3 缺失的技术选型

| 需要选型的领域 | 建议 |
|---------------|------|
| API 文档 | FastAPI 内置 OpenAPI/Swagger，需要在 INFRA-004 中明确启用并配置 |
| 数据库迁移工具 | 文档提到 Alembic，确认正确。建议 autogenerate 模式 + 手动审核 |
| 任务队列（异步执行） | Redis Streams 用于信号管道，但通用的后台任务（如 embedding 生成、邮件发送）建议用 Celery + Redis 作为 Broker |
| 密钥管理 | 平台 Cookie / API Key 需要加密存储。建议使用 Python cryptography 库 + 环境变量管理主密钥 |

---

## 八、总结与优先行动项

### 必须在开发启动前完成的决策

| # | 决策项 | 负责人 | 截止时间 |
|---|--------|--------|---------|
| 1 | 确定身份认证方案并补充 AUTH 任务 | 架构师 | Day 0 |
| 2 | 确定 Redis 持久化策略 + Outbox Pattern 决策 | 架构师 | Day 0 |
| 3 | 重新评估淘宝 Connector 技术可行性（Spike） | 开发 | Day 1-2 |
| 4 | 确定 n8n vs APScheduler 选型 | 架构师 | Day 1 |
| 5 | 补充测试策略和 CI 配置任务 | 架构师 | Day 0 |

### 文档本身需要补充的章节

| # | 章节 | 内容 |
|---|------|------|
| 1 | 安全架构 | 认证、授权、凭证管理、数据加密、审计日志 |
| 2 | 数据一致性 | 跨存储一致性策略、Outbox Pattern、补偿机制 |
| 3 | 容错与韧性 | Circuit Breaker、Retry、DLQ、降级策略 |
| 4 | 测试策略 | 单元/集成/E2E 测试规范、覆盖率要求、CI 配置 |
| 5 | 数据治理 | 保留策略、归档策略、隐私合规 |
| 6 | 部署架构 | 环境定义（dev/staging/prod）、灰度发布策略 |

---

### 最终评价

**评分：7.5 / 10**

这是一份高于平均水平的架构文档。需求抽象能力强，分层设计合理，任务拆分可执行。主要扣分点在于安全层缺失（致命）、数据一致性未定义（高风险）、时间估算偏乐观（执行风险）。

核心建议：**补全安全和一致性设计后再启动开发，而非边开发边补**。这两项如果在开发中期才引入，改造成本远大于预先设计。

---

*审查完成。基于本审查中发现的问题，以及对"AI 无人值守"含义的重新理解（指开发过程无人值守，而非系统运行时 AI 自主开发），已产出修正版架构设计 [ARCHITECTURE_V3.md](./ARCHITECTURE_V3.md)，包含技术选型全面更新、架构形态从微服务调整为模块化单体、基础设施从 7 个服务精简为 3 个等重大修正。*
