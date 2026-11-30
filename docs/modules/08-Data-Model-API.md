# Mica V4.5 Final · 08-Data-Model-API

> 正文分章摘录，原章节编号不变。以 ../Mica_V4.5_Final_Design.md 为唯一实施规范。


## 17. 核心数据模型与接口契约

### 17.1 逻辑对象与归属

先盘点现有数据库及 awiki 只读来源模型；下表是业务契约而非要求新建全部表。已有对象满足语义则复用。所有资源具有稳定 ID、workspace 边界、时间、版本/状态与审计字段。

| 对象 | 关键字段 | 权威归属 |
|---|---|---|
| Profile / Domain | scope, objective, depth, language, priority, config_ref | Mica 配置层 |
| Demand / WatchTarget | target, domain_refs, deadline, public_scope, status | Mica |
| SourceCatalog / SourceInstance | type, adapter, endpoint, access, health, capability | Mica |
| SourceBinding | source_ref, domain_ref, filters, schedule, lock | Mica |
| ConfigRevision / ConfigProposal | parent, payload, diff, approval, state | Mica |
| BootstrapRun / TaskRun | type, state, checkpoint, budget, lease, config_revision | Mica 现有运行层 |
| Candidate | source_ref, external_id, canonical_key, relevance, disposition | Mica 工作层 |
| SourceArtifact | source, version, hash, access, snapshot_ref | Mica 证据存储；外部仅可引用或授权快照 |
| Claim / EvidenceLink | assertion, type, qualifiers, artifact_ref, locator, relation | Mica 统一业务模型 |
| KnowledgePage | stable_id, body_hash, claims, domains, release_ref | Mica SQLite 清单 + 不可变 Markdown |
| KnowledgeDelta | kind, target, baseline, evidence, status | 候选 Mica，提交后绑定发布回执 |
| ReleaseOutbox | idempotency_key, base_release, payload_ref, state, receipt | Mica |
| Feedback / BudgetLedger | target, verdict, scope; reservation, usage, limit | Mica |
| Pack | id, version, manifest, checksum, license | 公共配置目录与用户安装记录 |

新增接入与验证对象：

| 对象 | 最小字段 | 权威归属 |
|---|---|---|
| ConnectorBinding | workspace_id, adapter, scope_ref, auth_ref, epoch, capabilities, status | Mica 配置；只读来源 |
| ExternalDocumentRef | connector_id, external_id, revision, source_uri, access, trust_state | Mica 引用及可重建索引；原文权威仍属外部 |
| RevisionRef | stable_id, release_id, body_hash, parent_ref, time | Mica 版本清单 |
| KnowledgePatch | target_ref, base_revision, operations, claim_refs, evidence_refs, policy_version | Mica 候选层 |
| VerificationResult | check_id, status, severity, evidence_refs, reason, factual_verdict, access_verdict, distribution_verdict, decision | Mica 审计层 |
| ReleaseReceipt | workspace_id, idempotency_key, payload_hash, release_id, manifest_hash, state | Mica 发布记录 |
| ExternalChange | connector_id, external_id, old_revision, new_revision, state | Mica 参考变化索引 |
| ImportRun / ExportRun | scope, inventory_hash, mapping_ref, release_ref, state, receipt | Mica 独立任务，不改变权威 |
| SharedCacheEntry | artifact_hash, schema_hash, model_revision, permission_scope, evidence_refs, expiry | Mica 缓存，可重建 |
| BlobObject / BlobRef / GcRun | digest, size, scope, ref_type, ref_id, state, policy_revision, lease | Mica CAS 与生命周期；详见第31章 |
| ProbeTrigger | workspace_id, origin(qa_miss/studio_gap), session_id, topic_key, public_query, at | Mica 显式探针触发记录（含 1h 去重） |
| InboxSnooze / AutonomyPolicy | item_ref, until; mode(auto_default/manual_strict), policy_revision | Mica 统一待办派生视图与二元自治配置 |
| DeliveryChannel / DeliveryRule | adapter, config_ref, privacy, quiet_hours, daily_cap; tier, rule_id | Mica 送达配置层 |
| DeliveryItem / DeliveryReceipt | source_ref, tier, rule_id, reason; channel_id, idempotency_key, state | Mica 送达 outbox 与回执（不存正文副本） |
| UsageEvent | target_type, target_id, release_id, action, actor, context_ref, at | Mica 本地使用谱系（严格不外发） |

```mermaid
erDiagram
    PROFILE ||--o{ DOMAIN : configures
    DOMAIN ||--o{ DEMAND : owns
    DOMAIN ||--o{ SOURCE_BINDING : uses
    SOURCE_INSTANCE ||--o{ SOURCE_BINDING : binds
    CONFIG_REVISION ||--o{ TASK_RUN : governs
    TASK_RUN ||--o{ CANDIDATE : discovers
    CANDIDATE }o--o{ ARTIFACT : resolves
    ARTIFACT ||--o{ EVIDENCE_LINK : locates
    CLAIM ||--o{ EVIDENCE_LINK : supported_by
    KNOWLEDGE_PAGE }o--o{ CLAIM : organizes
    KNOWLEDGE_PAGE ||--o{ KNOWLEDGE_DELTA : evolves
    KNOWLEDGE_DELTA }o--o{ EVIDENCE_LINK : justifies
```

ER 图表达逻辑关系，不要求跨服务直接外键。跨边界使用稳定引用与契约校验；工作层不保存第二份可独立修改的正式知识 SSOT。

### 17.2 建议 REST API

以 `/api/v1` 为逻辑前缀；保留现有 API 兼容层，实际路由名经盘点确认。读接口分页、过滤并限制大小；写操作校验 workspace、权限、版本，使用幂等键或 `If-Match` 防止重复提交与并发覆盖。

| 方法与路径 | 语义 |
|---|---|
| `POST /bootstrap/runs` | 创建有预算的初始化任务，返回 run_id |
| `GET /bootstrap/runs/{id}` | 阶段、部分结果、失败和候选配置 |
| `POST /bootstrap/runs/{id}/pause` | 暂停后续任务 |
| `POST /bootstrap/runs/{id}/resume` | 在当前授权内恢复 |
| `POST /bootstrap/runs/{id}/cancel` | 取消未完成调用 |
| `GET/PUT /profile` | 查看和更新工作画像，版本冲突返回 409 |
| `GET/POST /domains` | 列表及新建领域 |
| `PATCH /domains/{id}` | 编辑目标/深度/优先级 |
| `GET/POST /demands` | 管理工作关注 |
| `GET/POST /sources` | 来源列表及添加候选 |
| `POST /sources/{id}/validate` | 安全及样本验证任务 |
| `PATCH /bindings/{id}` | 更新绑定、锁定、启停 |
| `GET /config/proposals/{id}` | 配置草案、差异与授权变化 |
| `POST /config/proposals/{id}/approve` | 校验并原子激活 |
| `POST /config/revisions/{id}/rollback` | 创建回滚版本，不恢复撤销权限 |
| `GET /today` | 已发布知识精选、冲突候选与覆盖状态 |
| `GET /knowledge/search` | 统一知识检索 |
| `GET /knowledge/{id}` | 知识详情和版本 |
| `GET /evidence/{id}` | 原文定位、来源和验证状态 |
| `GET /changes` | 已提交变化流 |
| `POST /feedback` | 记录明确用户反馈 |
| `GET /runs/{id}/events` | SSE 任务事件，支持断线续读 |
| `GET /usage` | 预算、Token、网络及各阶段运行汇总 |
| `POST /packs/import` | 校验并生成导入草案 |
| `POST /packs/export` | 生成已脱敏的配置包 |
| `POST /exports` | 指定 release、格式、范围；检查分发授权，生成新包 |
| `GET /demands?state=suggested` | 需求候选及信号依据列表 |
| `POST /demands/{id}/accept` | 返回预算预估与将外发 `public_query` 预览，确认后转 active |
| `POST /demands/{id}/dismiss` | 记录忽略原因并设置抑制期 |
| `GET /focus-reviews/latest` | 最近一次月度关注回顾 |
| `GET/POST /delivery/channels` | 送达渠道列表与新增 |
| `POST /delivery/channels/{id}/test` | 发送测试送达消息 |
| `GET/PUT /delivery/rules` | 四级送达 × 渠道矩阵、上限与安静时段 |
| `GET /delivery/preview` | 预览下一次 T1/T2 推送内容 |
| `GET /delivery/history` | 送达记录与失败原因 |
| `GET /f/{token}` | 一键反馈签名短链（单次消费，7 天有效） |
| `GET /inbox` | 统一待办收件箱派生视图（按影响分排序） |
| `POST /inbox/{item_ref}/snooze` | 延后待办项 |
| `GET/PUT /autonomy` | 查看或切换二元自治模式（`auto_default / manual_strict`，生成 ConfigRevision） |
| `POST /exports/share-card` | 基于可公开证据独立生成公开 Knowledge Diff / 方案对比分享卡（经预检与人工授权；禁止仅删私有字段外发混合推演结果） |
| `POST /exports/evidence-appendix` | 生成或导出定稿成果「可核验证据附录」静态页/尾注 |
| `GET /autonomy/logs` | 自动处理日志与一键撤销入口 |

SSE 事件扩展包括 `run.started`、`source.candidate`、`source.validated`、`config.proposed`、`knowledge.published`、`budget.exhausted`、`run.partial`、`run.completed`、`run.failed`，以及 `demand.suggested`、`demand.satisfied`、`demand.insufficient`、`delivery.sent`、`delivery.failed`、`impact.detected`。事件有 sequence、run_id、时间、阶段、可见 payload；断线通过事件 ID 恢复，事件日志中不得出现密钥或私有原文。统一错误包括 invalid_config、permission_denied、budget_exhausted、unsupported_adapter、provider_unavailable、conflict、publish_pending。用户界面显示可操作原因与部分结果，不泄露堆栈。

### 17.2a 外部知识接入、导出与存储 API

| 方法与路径 | 逻辑契约 |
|---|---|
| GET/POST `/connectors` | 列举或注册只读连接；管理员显式批准范围 |
| POST `/connectors/{id}/probe` | 连通、版本、权限与可读范围探测 |
| POST `/connectors/{id}/scan` | 有界只读扫描，返回 run_id |
| POST `/connectors/{id}/revoke` | 撤销授权、停止任务、处理派生缓存 |
| GET `/external-documents/{id}` | 按权限读取已知参考及来源状态 |
| POST `/imports` | 执行只读导入 dry-run，返回计数、映射、许可与缺失证据 |
| POST `/imports/{id}/approve` | 绑定库存哈希、授权；候选进入正常核验 |
| GET `/imports/{id}` | 进度、失败及幂等回执 |
| GET `/exports/{id}` | 导出进度、校验和、失败与可下载结果 |
| GET `/releases/{id}` | 已确认内部 release 及回执，或 pending |
| GET `/verification/{id}` | 按授权返回核验结果 |
| GET `/storage/usage` | 实际物理占用、逻辑引用、保护量及可回收估计 |
| POST `/storage/gc/preview` | 生成带策略版本的 dry-run 计划 |
| POST `/storage/gc/{id}/approve` | 重新检查引用及权限后执行；不接受任意删除路径 |

候选接口路径由现有代码校准。写操作使用 `Idempotency-Key` 和必要的 `If-Match`；`409 conflict` 返回基线及可见差异；`403 forbidden` 不泄漏路径/资料；`422 unsupported_capability` 不伪造能力；`202 accepted` 仅排队；`503 source_unavailable` 只影响相应来源。统一响应 `{data, request_id, error:{code,message,retryable,details}, meta:{workspace_id,cursor}}`。SSE `connector.probed`、`connector.changed`、`connector.revoked`、`release.confirmed`、`export.completed`、`storage.gc_completed` 只在持久事件后发出。旧 `/backends` API 若真实存在，只提供兼容读取或明确迁移提示，不保留切换权威库功能。

### 17.3 任务与发布一致性

任务状态 `queued → leased → running → succeeded/partial/failed/cancelled`，暂停单独保留 checkpoint。租约过期由恢复任务接管，原任务必须检查租约 epoch 后才提交；外部调用不能保证 exactly-once，使用幂等键、内容去重、游标提交与账本避免重复副作用。发布请求记录基线版本，冲突后重新对齐；网络超时先查询回执，不能盲目再次发布。SSE 及可选导出任务均在权威提交后触发，可独立重试。
