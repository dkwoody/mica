# Mica V4.5 Final · 02-System-Architecture

> 正文分章摘录，原章节编号不变。以 ../Mica_V4.5_Final_Design.md 为唯一实施规范。


## 7. 总体系统架构与部署模式

### 7.1 五大逻辑能力与唯一内部存储

```mermaid
flowchart TB
 U[Today / Library / Discovery / Studio / CLI] --> D[Demand / Bootstrap]
 D --> A[Acquire / Filter]
 EXT[可选外部知识: Markdown / Obsidian / OKF / AstraWiki] --> R[只读 KnowledgeReader]
 R --> A
 R --> L[Align: 权威知识与授权参考]
 A --> E[Extract: Claims + Evidence]
 E --> L --> X[Delta] --> C[Compile: Knowledge Patch] --> V[Verification Gate]
 V --> K[Mica Knowledge Store: 唯一发布权威]
 K --> L
 K --> Q[Library / MCP / REST]
 K --> S[Studio: 选题 / 研究 / 母稿]
 K --> O[可选单向 Exporter]
 O --> F[Markdown / OKF / 授权外部目录]
 S --> D
 S --> V
 S --> P[渠道预检 / 人工授权 / 发布]
 B[Runtime / SQLite / CAS / Budget / GC] -.-> K
 H[Shared Knowledge Cache] -.-> E
```

Engine 的 Acquisition、Demand、Delta、Compiler 与 Studio 的 Creation 是逻辑能力，不新建五个服务。Extract/Align 明确区分，统一 Gate 负责核验。复用现有 Python/Starlette、React/Vite、SQLite WAL、Runtime、模型路由及 editorial/sidecar 双泳道，以源码为准。唯一内部 KnowledgeStore 负责发布、检索、版本、证据；外部 Reader 与 Exporter 为外围模块，无权调用内部提交。外部不可用时不得阻塞与该来源无关的采集、知识阅读或创作。

### 7.2 部署形态

| 模式 | 最小组成 | 说明 |
|---|---|---|
| Standalone（默认） | Mica Web + Runtime + SQLite + CAS/Markdown | 无须 AstraWiki、Obsidian、OKF 或 GPU |
| Headless | 同一核心 + CLI/MCP/API | 不依赖 Web |
| Optional connectors | Mica + 授权的外部目录或服务 | 只读输入；输出另行授权；不替换内部库 |

保留 systemd 和 Compose，默认不启动任何外部知识库。数据卷、外部只读挂载、可选输出目录隔离；默认非 root、回环访问。远程连接器仅允许明确配置的主机与范围，不能将其权限授予公网采集器。模型/搜索可替换，无 LLM 基础采集和检索降级。

### 7.3 权威归属与一致性

- 每个 workspace 唯一 Mica 正式知识清单，由 SQLite 提交事务决定当前 release；正文是不可变 Markdown 对象，以 SHA-256 绑定；不维护第二个可独立编辑的正式正文。普通可读 Markdown 目录是导出视图，不是另一个写入权威。
- SQLite 管理配置、任务、预算、候选、Claim/Evidence、版本指针、Delta、审计及发布回执；CAS 文件存正文、许可允许的原始资料和附件；搜索索引为可重建派生数据。Studio 母稿独立版本，回流为衍生知识。
- 先持久化不可变对象，再用短 SQLite 事务更新清单、版本、证据引用、变化流和 outbox。Mica 读者固定 release 读取；没有任何跨外部系统的事务。导出失败不回滚正式知识发布。
- 外部文档是参考，导入必须带来源、版本及初始信任状态；删除、撤权和过期触发重新评估。用户不必把外部所有内容迁入 Mica。

### 7.4 Shared Knowledge Cache

共享内容仅限权限允许的原始解析、确定性指纹、客观陈述提取及根证据定位。键为 `artifact_hash + parser_version + extraction_schema_hash + model_revision + prompt_version + policy_version + permission_scope`，必要时追加语言、OCR/图表提取版本；不可复用受限授权、租户私有、带个人提示词的结果。缓存值包含证据谱系及有效期限，来源撤回、许可变化、模型/规则重大变更触发失效/重核。缓存命中不代表事实已通过当前 workspace 核验。Align、Delta、个人相关性、局部编译和 Studio 仍按用户基线独立执行。先在单机跨领域验证去重收益，云端公共共享后续实施；禁止私有工作区信息进入公共缓存键、查询、日志或内容。
