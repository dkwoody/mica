# Mica V4.5 Final · 05-Knowledge-Store-and-Integration

> 正文分章摘录，原章节编号不变。以 ../Mica_V4.5_Final_Design.md 为唯一实施规范。


## 14. 独立知识库、外部只读接入与开放输出

### 14.1 架构决议：不是多后端管理平台

Mica 只有一个内部知识存储实现。Markdown 是正文表示，SQLite 是事务性权威清单，CAS 是不可变内容存储；三者为一个逻辑知识库，不是三个独立 SSOT。外部知识系统仅作为可选输入，或经授权接收独立导出。无需安装 AstraWiki、Obsidian，不以 OKF 作为内部必需规范。禁止实现多后端等价事务、通用笔记合并、任意双向同步、跨库自动迁移、通用知识图谱、外部权限重建。

| 模块 | 职责 | 不负责 |
|---|---|---|
| KnowledgeStore | 内部发布、读取、版本、证据关联、基础索引 | 对外部库的事务与同步 |
| KnowledgeReader | 只读枚举、读取、稳定引用及变化检测 | 外部写入、删除、重命名 |
| Codec | 文档格式解析、输出映射与验证 | 网络、事务、审计、采集调度 |
| KnowledgeExporter | 从固定 release 生成独立输出 | 成为第二权威、回流覆盖、实时同步 |

### 14.2 内部轻量存储契约与最小外部接口

以下为候选逻辑协议，Phase 0 校准现有代码；不要求按类名重写。

```python
class KnowledgeStore(Protocol):
    def get(self, page_id: str, release_id: str | None = None) -> KnowledgePage: ...
    def search(self, query: SearchRequest) -> SearchPage: ...
    def commit(self, verified_patch: VerifiedPatch, base_release: str,
               operation_id: str) -> ReleaseReceipt: ...
    def receipt(self, operation_id: str) -> ReleaseReceipt: ...
    def changes(self, cursor: str | None) -> ChangePage: ...

class KnowledgeReader(Protocol):
    def capabilities(self) -> ReadCapabilities: ...
    def list_documents(self, cursor: str | None = None) -> DocumentPage: ...
    def read_document(self, external_id: str) -> ExternalDocument: ...

class KnowledgeExporter(Protocol):
    def export(self, release_id: str, request: ExportRequest,
               operation_id: str) -> ExportReceipt: ...
```

Reader 接收已绑定工作区、授权范围的实例，不能由模型任意构造路径或 endpoint。ExternalDocument 最小字段：external_id、title、content（或有界流）、media_type、revision（可用 ETag 或内容 hash）、source_uri、observed_at、metadata、access_scope、trust_state。未知字段保留为不可信扩展，不执行其中的指令。读取返回 `ok / not_found / forbidden / unavailable / unsupported / changed`；分页游标绑定 connector、授权 epoch 及快照/扫描代次，限制页大小。全量扫描非一致快照时必须标明；删除仅在完整成功扫描后认定，失败不等于不存在。没有原生版本时计算内容指纹；稳定 ID 无法保证的重命名视为新候选或人工映射，不猜测覆盖。

能力声明只包含 read、enumerate、stable_identity、revision、change_feed、native_search 等可选能力。缺原生检索时对授权材料使用轻量可重建索引；缺变化流时定期扫描；不强制外部原生历史、事务或证据模型。原始字节按授权读取/保存，私有资料默认不送外部模型。适配器不得调用内部 commit；只有 Engine 的已核验补丁可提交。新增外部来源只增加 Reader/Codec、注册配置和测试，不修改 Engine/Studio/Gate 核心逻辑。

### 14.3 数据布局与原子发布

```text
app-data/                        # Mica 独占、不是外部 Vault
├── runtime.sqlite               # 权威清单、事务、索引及引用
├── objects/sha256/               # 不可变 Markdown、合法原始证据、附件
├── staging/                     # 临时对象及导入/导出工作区
├── studio/                      # 既有草稿与母稿管理（权威记录在对应索引）
├── archive/                     # 可选冷归档，受引用保护
└── exports/                     # 独立导出包，可清理重建
```

Mica 管理的数据目录不得作为 Obsidian 可写 Vault 使用。正文采用 UTF-8 Markdown，SQLite 中 `page_id/revision_id/release_id/body_hash` 引用 CAS。对外可生成正常 `.md` 文件、相对链接及 sidecar manifest；不是直接修改 CAS。历史版本保存内容引用，不复制整个目录。首发全文检索采用 FTS5（中文分词策略需实测）；可选语义索引，搜索索引可重建，不承担权威状态。

1. 固定当前 release、任务 lease、权限与已核验 payload hash，生成最小补丁。先写临时对象，校验哈希、原子 rename 到同一文件系统的 CAS，按耐久性要求 fsync 文件及目录。
2. 在短 SQLite 事务内重新校验授权、lease epoch、base_release 和对象存在，插入新版本、Claim/Evidence 关系、清单、引用根、Delta、幂等回执与 outbox，更新当前 release 指针；并发基线冲突重新对齐。禁止事务中长时间模型调用。
3. 提交前崩溃仅遗留未引用对象，不暴露为正式知识；提交后重启读取回执，重复操作同 key 同 payload 返回原回执，异 payload 冲突。已确认发布才发送 SSE。搜索索引异步时显示索引水位或回退权威读取，不能混用未提交数据。
4. SQLite 与 CAS 是一个协调备份单元：在一致性快照/备份 pin 内保存清单和全部可达对象，恢复校验引用及哈希，不能单独备份 SQLite 就宣称完整。损坏对象阻断相关证据或知识读取并显示降级；不伪造原文。
5. CAS 清理由第31章统一负责。单机实现不承诺外部文件系统多文档事务或网络 exactly-once；不为了外部读取实现分布式事务。

### 14.4 连接器、导入与单向导出

| 外部生态 | 输入 | 输出 | 首发边界 |
|---|---|---|---|
| Markdown | 目录只读扫描，常用文本和元数据 | 普通 Markdown + manifest | 核心必需 |
| Obsidian | 授权 Vault 只读；常见 wikilink、frontmatter 可解析，未知扩展保留原始参考 | 独立 Markdown 包供用户放入 Vault | Phase 3 基础接入；不写原笔记或 .obsidian，不承诺复杂语法往返 |
| OKF | 固定规范版本解析，校验后作为参考 | 独立版本化 Codec 生成合法 bundle | Phase 3 独立认证；未完成不宣称支持，不阻塞核心 |
| AstraWiki | 复用现有只读 API/授权导出文件；按实际接口映射 | 可选未来显式独立发布适配 | Phase 0 盘点、Phase 2 优先只读与存量迁移；不依赖其发布能力 |
| Git/Notion/其他 | 社区按最小 Reader 契约扩展 | 独立可选 Exporter | 后续按需求 |

OKF 是知识表达规范，Obsidian 是 Vault 应用，AstraWiki 是服务。共享 FileReader 负责安全路径、编码、目录扫描、指纹；Codec 仅 `decode/encode/validate`，不建设三个存储引擎。OKF 以实施时官方规范（https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md）固定 tag/commit；扩展字段用规范允许方式或 sidecar；无法表达的语义报告损失。外部笔记默认 USER_OWNED、只读、未经核验；Mica 创建的已验证知识仅在内部更新。作者经验、个人观点、AI 衍生文稿分别标明性质，不自动升级事实。引用外部内容必须绑定版本及访问许可；撤权按政策撤销访问与重评派生知识。

导入只是复制经授权的参考或候选，不把外部库直接变成内部权威；需要发布的内容通过 Extract/Align/Gate。支持元数据优先、选择性导入、dry-run、稳定映射、原文缺失清单及幂等回执。已有 AstraWiki 继续原地保存，迁移先备份、试导入并验证引用/Studio 回归，维护者确认后切换 Mica 自身读取路径，旧库不删除、不覆盖。无法取回旧证据的记录标待复核，不虚构历史。

导出从固定 release 生成新目录/压缩包，检查许可、授权、路径和同名冲突；默认下载或手动放入外部库，若授权直接输出目录，只创建新版本包，不覆盖任何已有文件。记录 payload hash、operation_id、目标范围及回执，超时标 unknown 并核查，不盲目重试。输出失败不影响内部 release。外部修改不会自动回写；显式只读导入作为新候选。外部 Reader 排除 Mica 自身导出目录或识别派生指纹，防止自我引用循环。

兼容认证分为 R1（枚举/读取/身份）、R2（可选版本与变化）、E1（安全新包输出）、E2（格式一致性）；按声明测试而非强制全能力。自有库通过全部适用内部安全门禁；外部插件失败只影响该插件，不影响核心。禁止把外部资料不可用伪装为已删除或无新知识。
### 14.5 MCP 与 API：六个只读原语

| 工具 | 输入 | 输出 |
|---|---|---|
| search_knowledge | query, domain?, valid_only=true, limit | 匹配知识、证据级别、版本、状态、cursor |
| get_knowledge | id, version? | 正文、条件、版本及证据引用 |
| get_evidence | evidence_id | 可访问根原文定位、版本、访问状态 |
| list_changes | since_cursor, domain?, delta_kinds?, limit | 已提交的变化流及续读游标 |
| get_domain_brief | domain, since_cursor?, max_items=5 | 高信噪比增量及相关性解释 |
| verify_statement | statement, domain?, as_of_release? | supported / contradicted / unknown、支持与反对证据、条件、版本、证据时间 |

`verify_statement` 只评价授权知识库、指定基线下的证据支持关系，非全网事实裁决；相互冲突或不可比的证据映射 unknown 并显式标记 `conflict` 或 `incomparable`。无证据不能返回 contradicted。默认 `valid_only` 排除候选/过期不适用/无权限结果；历史版本可显式查询并展示时效。限制结果数、文本大小、超时与工具成本；远程鉴权按工作区/领域授权，stdio 或受支持 HTTP transport 通过真实客户端测试。不通过 MCP 隐式启动外部采集、付费调用或写入。当 `search_knowledge` 无有效结果或 `verify_statement` 返回 `unknown` 时，记录本地未命中计数供月度回顾统计（见 §8.5），不隐式创建外搜任务；当客户端通过 `get_knowledge` 或 `get_evidence` 实际获取条目详情时，记录本地 `mcp_fetched` 使用事件（见 §15.4）。REST 与文件导出使用同一 ACL；外部连接器与输出不得泄漏私有数据。
