# Mica V4.5 Final · 03-Knowledge-Acquisition

> 正文分章摘录，原章节编号不变。以 ../Mica_V4.5_Final_Design.md 为唯一实施规范。


## 8. 个人画像、知识领域与知识需求

### 8.1 概念模型

| 对象 | 作用 | 生命周期 |
|---|---|---|
| Profile | 用户职业、专业深度、语言、目标、偏好 | 长期，可修改 |
| Domain | 一组长期关注的知识主题、分类和获取策略 | 数月或数年 |
| Focus / Demand | 当前工作任务、私有工程/业务约束（`constraints`，`local_only`）与待解问题探针 | 临时或长期 |
| WatchTarget | 具体标准、仓库、作者、期刊、产品等 | 独立启停 |
| DomainMap | 可选的领域知识分类和覆盖目标 | 渐进构建 |
| SourceBinding | 某来源对某领域的具体获取参数 | 随反馈调整 |

历史 ResearchProfile/ResearchDomain/ResearchQuestion 等内部对象可沿用，产品命名不要求数据库立即重命名。Domain 是配置，不是固定枚举；一个来源可支持多个领域，一个知识页可被多个领域引用。

### 8.2 最小配置样例

```yaml
schema_version: 1
profile:
  occupation: 研发工程师
  goal: 跟踪前沿技术，理解原理与实现，服务日常研发及创新
  depth: expert
  languages: [en, zh]
domains:
  - id: switch-asic
    title: 交换芯片技术实现
    weight: 40
  - id: switch-software
    title: 交换机软件
    weight: 30
  - id: ai-engineering
    title: AI 工程学
    weight: 30
focuses:
  - id: nextgen-sdk-resource
    title: 下一代 SDK 资源管理
    constraints:
      local_only: true
      items: ["目标交换容量 51.2T", "需兼容 SONiC 202405 基线", "单板内存预算限制"]
policy_ref: default-knowledge-policy
privacy:
  external_queries: public_terms_only
  allow_paid_sources: false
  allow_private_content_to_external_model: false
```

这里只演示结构与建议权重，不是完整可导入配置。生成器必须同时输出被引用对象并通过 schema 和引用校验；不能把示例用户的领域打包进默认运行逻辑。权重仅用于资源分配，不是知识质量权重。

### 8.3 Demand 的轻量实现与生命周期

首发支持用户直接添加工作关注与私有约束（`constraints`，严格 `local_only`），或通过「显式待解问题探针（Open Question Probe）」挂起长期监听，记录目标、来源类型（`origin`）、触发引用（`signal_refs`）、关联领域、公开查询表达式（`public_query`）、本地私有上下文引用（`private_context_ref`）、优先级、可选截止日期、满足回执（`satisfied_by`）、满足通知开关（`notify_on_satisfied`）、冷却期（`cooldown_until`）、抑制期（`suppressed_until`）和状态；可复用已有研究问题对象。任务完成后停止额外预算，知识保留。

```yaml
Demand:
  state: suggested | active | satisfied | insufficient | dismissed | closed
  origin: user | qa_miss | studio_gap
  signal_refs: [ProbeTrigger.id]
  public_query: "..."
  private_context_ref: null
  satisfied_by: [release_id]
  notify_on_satisfied: true   # qa_miss / studio_gap 默认为 true
  suppressed_until: null      # dismissed 后默认抑制 90 天
  cooldown_until: null        # insufficient 结束后默认冷却 14–30 天，避免无公开资料问题反复外搜
```

```mermaid
stateDiagram-v2
    [*] --> suggested: 问答/产出缺证弹出内联卡片
    [*] --> active: 用户手动添加
    suggested --> active: 用户一键编辑/确认 public_query
    suggested --> dismissed: 用户忽略(设置抑制期)
    dismissed --> suggested: 抑制期内用户重新显式触发 Q1/Q2
    active --> satisfied: 获得足够证据(触发 T0 回响)
    active --> insufficient: 预算耗尽或无公开资料(进入 14-30 天冷却)
    insufficient --> active: 冷却期满或用户手动重开
    satisfied --> closed
    insufficient --> closed
```

**隐私硬约束（MUST，P01）**：`local_only` 内容及其派生信息不得发送到未经授权的网络目的地；一般性外部模型授权不得覆盖 `local_only` 约束。用户导入的本地一手资料默认按该约束处理。`public_query` 生成规则为：(1) 生成候选词时同样不得把私有原文送至云模型，仅允许在已授权私有执行边界内模型或本地规则抽取通用词根；(2) 必须由用户在内联探针卡片中预览并确认/修改后才可激活外搜，未经确认任何 Demand 不得自动触发公网搜索。

### 8.4 显式待解问题探针与「问题有答案了」

![图 20 待解问题探针与回响](../assets/20-question-probe.png)

#### 8.4.1 为什么用「显式探针」替代后台隐式信号聚类

后台对浏览点击（Q4）、取消动作（Q3）、MCP 噪声未命中（Q5）做半衰期 embedding 聚类，不仅引入额外索引维护成本，且在默认禁止私有上下文外发下极易触发脱敏死锁。V4.5 将需求感知收敛为高确定性的**显式待解问题探针（Open Question Probe）**——直接绑定用户当下明确「想找却找不到」的两种高信噪比时刻：

| 探针触发源 | 触发时刻 | 交互方式 | 去重与冷却规则 |
|---|---|---|---|
| **Q1 问答无答案** | 全局问答返回 unknown / 证据不足（§6.3） | 问答结果下方内联弹出「挂起为问题探针」卡片（预填 `public_query` 供确认/编辑） | **同会话 1 小时内近似追问合并提示 1 次**，防止连续追问刷屏 |
| **Q2 产出缺证** | 工作产物对比表出现 `unknown` 格或母稿 `research.gap_found`（§24.1b、§27.2） | 缺证格/大纲旁一键点击「挂起监听补证」 | 同一缺证项仅挂 1 个探针；以 `insufficient` 结束自动写入 **14–30 天 `cooldown_until`**，冷却期内不重复触发外搜 |

> 注：原隐式阅读频次与 MCP 未命中不再自动创建 Demand；MCP 未命中事件（§14.5）与分支零使用（Q7）仅作为简单 SQL 计数，在月度回顾中提示用户自行审阅。

#### 8.4.2 「你问过的问题，有答案了」（P0 MUST，P04 修正）

创建探针时绑定原问题或原缺证项及明确满足条件（默认：原问题能够获得有证据支持、适用条件明确的回答），不新增状态机状态：
1. **先重跑验证，再转 `satisfied`**：新 release 到达后先固定该 release 重跑原问答/缺证检查；只有达到满足条件并通过既有证据门禁后，才将 Demand 转为 `satisfied`、写入 `satisfied_by` 并发出一次 T0 回响（§11.4 规则 R4）；
2. **部分证据不误报**：相关但不足以回答原问题的证据仅记录为进展，Demand 保持 `active`；预算耗尽仍按原 `insufficient` 处理并进入 14–30 天冷却。`satisfied` 仅表示已满足探针约定的证据支持，不代表整个工程问题已解决或决策已批准；
3. **直达证据与产物**：点击深链直达完整回答与原文证据抽屉，或一键填入原工作产物的 `unknown` 格（若原问题涉及受限/私有内容，第三方通道通知遵守 §11.4.5 去敏规则）。

### 8.5 月度关注回顾

每月 1 日通过简单 SQL 统计生成一份月度回顾，作为单一 `ConfigProposal` 进入待办收件箱，供用户一次处理：
- **高频未命中汇总**：本月问答与 MCP `search_knowledge` / `verify_statement` 返回 `unknown` 最多的 Top 5 主题，供用户决定是否新建关注或补充本地资料；
- **冷分支清单（Q7）**：连续 60 天零使用且无 Delta 的 DomainMap 分支，建议降低采集频率或预算（**锁定分支仅提示，MUST NOT 建议删除**）；
- **本月探针闭环统计**：`satisfied` 与 `insufficient`（冷却中）数量及原因；
- **来源使用贡献变化**（§15.4）：高贡献与零贡献来源对比（保护低频高价值源）。

## 9. AI 智能初始化与知识源自主学习

### 9.1 初始化不是模型推荐网站

```mermaid
flowchart TD
    I[自然语言画像] --> N[结构化意图与权限确认]
    N --> T[匹配可选领域模板]
    N --> L[领域学习：公开权威资料]
    T --> L
    L --> M[初始术语与知识分类]
    M --> Q[按分类与目标生成查询]
    Q --> D[发现候选来源]
    D --> V[真实访问与试采集]
    V -->|通过| C[生成配置草案]
    V -->|失败/受限| X[记录原因与替代路径]
    C --> A[确认与激活]
    A --> P[首批知识交付]
    P --> E[渐进扩展与补齐]
```

AI 领域学习优先采用用户导入的领域精选包（Curated Pack）、用户直接提供的权威源列表与本地核心标准 PDF；当面向未知领域补充发现时，使用真实公开资料及其出处来理解术语、核心机制与资料类型，不要求学术本体，严禁盲目全网猜源。关闭全部模板时仍可通过通用搜索与适配器完成初始化。AI 不凭记忆宣布 URL 已可采集。

### 9.2 阶段契约

| 阶段 | 输入 | 输出及验收 |
|---|---|---|
| 意图解析 | 用户文本、可选偏好 | Profile 草案、领域与排除项、需确认的推断 |
| 领域学习 | 公开查询范围 | 初始知识分类、术语与可追踪学习依据 |
| 来源发现 | 领域术语、种子、模板 | 候选入口、来源类型、发现理由 |
| 来源验证 | 候选 URL、权限策略 | 可达性、适配器、样本、许可状态、失败原因 |
| 试采集 | 有界样本窗口 | 相关性、深度、解析与去重质量的初始评价 |
| 配置编译 | 通过验证的源与用户偏好 | 可解析、可编辑、无悬挂引用的配置草案 |
| 确认激活 | 配置 diff、预算、自治等级 | 原子激活的版本、任务计划与审批记录 |
| 基线构建 | 已激活来源、DomainMap 分支、基线预算 | 每个分支 1 页「领域现状」（或明确「资料不足」）；近 90 天关键变化以 Diff 呈现（见 §9.4） |
| 首批交付 | 获批来源、基线结果 | 至少 1 个分支现状页 + 近 90 天变化时间线 + 首批精选（或明确无结果/失败） |
| 渐进扩展 | 反馈、覆盖缺口 | 新候选配置；高影响修改需要授权 |

建议初次任务限 12 次搜索、40 个候选、8 个来源试采样、20 次全文请求（示例上限，可按服务及用户预算调整）。单源至少取得一条可解析的真实内容样本或明确 metadata-only 状态，不能用首页返回 200 代替接入验证。采集源验证包括 URL/重定向安全、协议、内容类型、访问规则与权利判断、实际提取、重复与适用性。受限内容只保留合法元数据与链接，不绕过付费墙或登录限制。

### 9.3 状态机与恢复

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Discovering: 授权
    Discovering --> Review: 部分或全部来源通过
    Review --> Active: 确认配置
    Review --> Discovering: 修订需求
    Discovering --> Paused: 暂停或预算耗尽
    Paused --> Discovering: 恢复检查点
    Discovering --> Failed: 不可恢复错误
    Failed --> Discovering: 修正后重试
    Active --> Expanding: 后续发现
    Expanding --> Review: 高影响变更
    Expanding --> Active: 授权内调整
    Draft --> Cancelled
    Discovering --> Cancelled
    Paused --> Cancelled
```

BootstrapRun 记录阶段、配置版本、任务检查点、实际预算、来源通过/失败与候选结果；同一阶段重试幂等，不重新执行已完成下载和审批。取消停止新增外部调用，保留合法已完成结果和已确认配置。用户未授权的草案不得写入生效配置。配置改变后，尚未运行的旧任务必须重新校验当前授权；已撤销的权限优先于历史快照。

### 9.4 冷启动领域基线：先现状、后变化

新用户的知识库初始为空，若直接对前几周到来的每条资料判为 `NEW`，Knowledge Diff 将无旧版可比，使产品在冷启动期退化为「更好的 RSS 摘要」。为此，初始化必须包含有界的「领域基线构建」环节：

1. **领域现状页固定结构**：每个 DomainMap 分支构建 1 页结构化现状页，包含六节：(1) 核心概念与术语；(2) 主流方案与实现机制；(3) 关键条件与技术取舍；(4) 当前代表性规范或成果（版本、日期）；(5) 开放问题；(6) 权威来源清单。所有陈述走正常 Extract → Compile → Gate 流水线，release 标记 `phase = baseline`。
2. **「先现状、后变化」构建顺序与数据源边界（防假 Diff）**：
   - **适用边界（MUST）**：双阶段 90 天 Diff **仅对具备显式版本号或清晰发布时序的权威源执行**（如标准组织 Spec、GitHub Release / Tag、arXiv 版本、官方 Changelog、用户导入的新旧两版规范 PDF）。对于缺乏历史快照的普通网页或工程博客，直接以当前资料构建现状页，**MUST NOT** 强行回溯旧版或硬凑虚假 Diff；
   - **第一步（构建 T-90 天现状）**：对符合时序条件的权威源，优先选取发布于 90 天前的上一版本/综述/代表作构建分支基准；
   - **第二步（叠加近 90 天变化）**：再将近 90 天内发布的新版本资料作为增量叠加上去，产出真实的 `UPDATE / STRENGTHEN / SUPERSEDE`，release 标记 `phase = baseline_recent`；
   - **退化处理**：若某分支缺乏 90 天前带版本资料，直接以当前资料构建现状，时间线仅按发布时间列出事件，不强行构造 Diff。
3. **资料优先级与独立预算**：资料选取按「最新正式规范 / 官方文档 > 近 3 年综述 > 顶会代表作 > 权威工程博客」排序。默认每分支预算建议：≤ 3 次搜索、≤ 5 份全文、≤ 1 次高能力模型编译（独立于 §9.2 初始化发现预算，在界面 D 经用户确认后执行，支持仅选部分分支建设）。
4. **渐进交付与基线结束**：每完成 1 个分支立即在界面 C 与 Today 呈现。全部选定分支完成或用户点击「足够了」后基线期结束，此后所有 Delta 均相对基线正式计算。

## 10. 知识源中心、适配器与可配置采集

### 10.1 配置分层

| 配置层 | 内容 | 示例 |
|---|---|---|
| Source Catalog | 可共享的来源主体、入口和能力 | arXiv、GitHub、某公开标准组织 |
| Source Instance | 用户实际启用的来源、参数、权限 | 某 RSS、仓库、学术查询 |
| Source Binding | 领域关联、过滤、调度、权重、锁定 | 同一 arXiv 绑定 AI 与数学使用不同分类 |
| Domain Pack | 领域分类、术语、质量与提取规则 | switch-asic、mathematics |
| Collection Policy | 获取方式、周期、预算、保留规则 | 每日固定源、每周探索 |

源目录是可选数据，不是内置业务逻辑。适配器只负责协议与结构转换，具体机构、仓库、关键词、URL 均在可替换配置中。空预制目录也应启动；用户能通过界面添加、修改、测试、导出来源。

### 10.2 Source Instance 样例

```yaml
schema_version: 1
sources:
  - id: example-arxiv
    catalog_ref: arxiv
    adapter: academic_arxiv
    endpoint: https://export.arxiv.org/api/query
    access: public_metadata
    credential_ref: null
    status: candidate
bindings:
  - id: ai-arxiv
    source_id: example-arxiv
    domain_id: ai-engineering
    query:
      categories: [cs.AI, cs.SE]
      terms: [agent, context engineering, software testing]
    schedule: {kind: interval, hours: 24}
    max_items_per_run: 30
    lock: false
  - id: math-arxiv
    source_id: example-arxiv
    domain_id: mathematics
    query:
      categories: [math.NT]
      terms: []
    schedule: {kind: interval, hours: 24}
    max_items_per_run: 20
    lock: false
```

这是声明式参数示例；接口访问、分类、查询语义、限流、许可及适配器名称需在真实实现中验证。候选源不得自动成为 active。禁止配置包定义任意 Python/JS、Shell 或未审核的网络访问权限。

### 10.3 统一采集适配器

| 类型 | 首发策略 | 增量机制 |
|---|---|---|
| RSS/Atom | 通用 feed 解析，复用成熟库 | GUID、时间窗、ETag、Last-Modified |
| Web page/list | 通用页面与允许的目录提取，必要时网页变化检测 | 内容哈希、结构化正文 diff |
| 学术 API | arXiv/OpenAlex 等候选服务，按许可与配额接入 | 稳定论文 ID、版本、时间/游标 |
| Git API | repo、release、设计文档、PR/Issue 过滤 | commit SHA、事件 ID、更新时间 |
| 通用搜索 API | 可替换 provider，用于未知来源与专项发现 | 查询指纹、时间窗、结果缓存 |
| 本地导入 | 文件/URL/Markdown、后续 BibTeX/RIS | 文件哈希、用户指定版本 |
| 专利/特殊数据库 | P1 或社区适配器 | 依 provider 能力；禁止绕过访问限制 |

建议逻辑接口（实现语言可按现有代码约定）：

```python
class SourceAdapter(Protocol):
    def validate(self, config, policy) -> ValidationResult: ...
    def discover(self, config, cursor, budget) -> CandidateBatch: ...
    def fetch(self, candidate, policy, budget) -> ArtifactResult: ...
    def capabilities(self) -> AdapterCapabilities: ...
```

`CandidateBatch` 携带候选、下一游标、检查窗口、失败与部分结果状态。游标仅在候选持久化成功后提交，重试不重复入库。`ArtifactResult` 保存实际版本、规范标识、来源时间、内容指纹、许可、快照位置与解析状态。源能力不支持某项操作时显式返回 unsupported，不由 LLM 猜测替代。使用稳定 ID（DOI、arXiv ID、规范 URL、仓库路径与 commit 等）结合内容指纹识别同一知识载体不同版本。

### 10.4 来源生命周期

`candidate → validating → probation → active → degraded / paused / retired`。验证失败记录失败类型（网络、访问限制、解析、配置不兼容、安全、预算）。metadata-only 是能力而非失败；它可以支持发现，但不足以支持未获取全文的具体机制结论。临时故障指数退避，持续故障提醒用户，不自动删除来源。用户禁用或锁定的来源不会被 AI 悄悄恢复。

## 11. 主动知识获取与调度引擎

### 11.1 五种路径

| 路径 | 目标 | 实现 |
|---|---|---|
| Monitoring | 捕获已知来源重要新内容 | 增量订阅、版本和实体监控 |
| Discovery | 发现未订阅的高价值内容及来源 | 动态查询、引用与可信出链 |
| Backfill | 补齐经典原理、历史关键资料 | 种子论文、综述、引用回溯、时间窗口 |
| Demand | 解决当前工作的知识需求 | 有界多轮任务，按需提高优先级 |
| Exploration | 发现相邻领域技术 | 独立小比例预算，避免信息茧房 |

首发保证 Monitoring、Discovery、基础 Backfill 可用；Demand 先支持用户触发；Exploration 默认在明确授权的预算内少量执行，可关闭。固定来源抓取与主动搜索共享候选和去重流水线，不生成两个独立日报。

### 11.2 调度与运行

复用 SQLite WAL 双泳道，知识采集和编译运行于 sidecar 或现有等价队列，Studio 使用 editorial，保持互不阻塞；两类任务共享全局预算账本，创作补证通过需求接口进入 sidecar。任务包含 workspace、配置 revision、类型、优先级、预算、幂等键、lease、checkpoint。跨任务依赖通过完成事件驱动，不强制按整点等待；每日简报读取当前已发布变化。每日创作灵感复用同一发布事件和已有知识索引，在 editorial 泳道按创作画像触发独立有界批次（详见 24.3a–24.3d、27.3）；不能阻塞 Engine、重复采集或为每个选题另跑全网搜索。

示例默认周期：每日 01:00 检查固定源，之后执行动态搜索及有限回填；**T0 在 release 提交后按规则即时触发；T1 每日 08:00 送达；T2 每周一 08:30 送达**；每周评估策略。时区、执行窗口、频率及通知可配置。低频标准按实际更新周期检查；不为追求活跃指标频繁抓取低频源。用户暂停后不新建任务，运行中的请求安全结算。错过调度窗口由配置决定补跑或跳过，避免重启后无限追赶。

### 11.3 预算与停止条件

工作区硬预算先预留核心源最低检查和用户批准的当前任务资源，其余按领域与任务权重分配；全局预算须在并行任务中原子预留并结算。单任务限制搜索次数、候选数、全文请求、引文深度、模型 Token、时间及成本。专项研究在问题得到足够证据、连续数轮没有新证据、预算耗尽或权限阻断时停止，报告部分结果及不足，不强行填补知识。

默认示例（非实际性能或定价）：每日搜索 20 次、全文 30 份、高成本模型处理 5–10 份候选，探索 10% 预算；按领域 40/30/30 分配只是发起人私有案例。预算不足时优先保证已选核心源，再降级深度处理。任何付费或更高风险访问须单独授权。

### 11.4 分级送达引擎

![图 22 分级送达与隐私预览](../assets/22-delivery.png)

#### 11.4.1 核心原则

- **唯一权威派生视图**：送达引擎是已提交知识变化流（`changes()`）的派生投影；`DeliveryItem` 仅存引用，不复制第二份知识正文。
- **可信前提**：仅送达通过 Verification Gate 的正式知识；`disputed` 条目若触发规则，仅以「争议记录」身份送达并显式标注。
- **零阻塞与零大模型依赖**：送达规划在 sidecar 轻量执行，不调用高成本模型；任何渠道发送失败均不回滚知识库 release。

#### 11.4.2 四级送达矩阵

| 级别 | 触发机制 | 默认预算上限 | 默认渠道 |
|---|---|---|---|
| **T0 即时提醒** | 满足 §11.4.3 任一确定性规则 | ≤ 2 条/天，超出并入 T1 并标注 | 通用 Webhook / SMTP 邮件（Phase 2 增加 Web Push） |
| **T1 每日精选** | Today 精选 3–5 条（沿用 §6.1） | 每日 1 次，时刻可配置（默认 08:00） | SMTP 邮件 / IM Webhook |
| **T2 每周回顾** | 每周结构化总结（§11.4.4） | 每周 1 次（默认周一 08:30） | SMTP 邮件 |
| **T3 按需查看** | Today、Library、MCP `list_changes`、私有 RSS | 无限制 | Web / MCP / RSS |

#### 11.4.3 T0 确定性触发规则

候选必须已通过 Gate（或为显式争议记录）且不处于基线期，满足任一规则即触发：

| 规则 | 确定性条件 |
|---|---|
| R1 关注变化 | `Delta.kind ∈ {SUPERSEDE, UPDATE, CONTRADICT}` 且目标知识关联 `active` 状态的 Focus 或 Demand |
| R2 锁定来源新版本 | 用户锁定的来源（规范、标准、关键仓库等）发布新版本且 `Delta.kind ≠ NO_CHANGE` |
| R3 成果受影响 | 变化命中用户某项定稿产出中 `key = true` 的引用论断（§25.4） |
| R4 问题有答案 | Demand 由 `active` 转为 `satisfied` 且 `origin ∈ {qa_miss, studio_gap}`（§8.4.3） |
| R5 监视目标事件 | 用户显式订阅的 WatchTarget（指定规范、仓库、作者）出现新事件 |

- **安静时段**：默认 22:00–08:00（工作区时区），时段内 T0 延后至结束时发送；标为「紧急」的 WatchTarget 例外。
- **跨级去重**：已由 T0 送达的条目在当日 T1 中标注「已提醒」且不占用精选名额；T2 中仅汇总一次。

#### 11.4.4 T2 每周回顾内容契约

固定七段：(1) 各领域本周变化计数及最重要的 3 条（附 Diff 链接）；(2) 本周 UVK 与产出数及自主记录节省时间汇总；(3) 冷启动基线进度（基线期内）；(4) 影响提醒汇总（§25.4）；(5) 待办收件箱摘要（≤ 5 项，§6.9）；(6) 默认自动演进模式自动处理日志及一键撤销链接；(7) 来源健康异常。

#### 11.4.5 消息格式、缺口点破渲染与隐私边界

```text
[更新] SAI 接口 xx 语义变化
旧：……  →  新：……
与你相关：你上周《下一代 SDK 资源管理》对比表里有 1 格标为 unknown，SAI v1.x 第 4 节刚好补上了硬件能力映射定义（打开产物）
证据：SAI v1.x 第 4 节（打开证据）
[有用] [已知] [不相关]
```

- **「与你相关」缺口/冲突点破渲染规则（零新增全库扫描）**：复用 §11.4.3 已命中的确定性关联直接渲染具体点破句，不新增后台全库语义扫旧笔记任务：
  1. **命中产物 `unknown` 格 / 缺证项**：`「你上周《{output_title}》里有 1 格标为 unknown，{source} {section} 刚好补上了该依据。」`
  2. **命中历史待解问题探针（R4）**：`「你 {n} 天前问过〈{question}〉，刚核验的 {k} 条新证据直接回答了这个问题。」`
  3. **命中活文档关键前提（R3）**：`「你《{output_title}》中标为关键前提的论断，刚被新资料 {delta_kind}（查看影响）。」`
  4. **降级红线（MUST）**：点破句引用的每个历史对象 MUST 绑定可点击的内部 ID 与原文证据；若仅命中宽泛领域而无具体缺口/冲突对象，MUST 退回普通标签说明（如 `命中关注「XXX」`），禁止由模型为追求温度而编造关联。
- **渠道隐私等级与受限通知去敏（MUST，P01）**：公开知识渠道可按配置选用 `summary | full`；对受限/私有资料及 `local_only` 派生内容的第三方通知，**MUST 默认仅发送无敏感标题、无摘要、无历史关联的通用提醒（如「Mica 有一条新更新」）及不携带业务内容的鉴权深链**；若渠道本身不允许暴露事件存在，则不发送。公开知识卡的私人相关性字段不得随卡自动外发；第三方 IM Webhook MUST NOT 发送私有标题、原文、参数或由私有参数推导的结论。
- **证据深链与签名反馈**：证据链接指向用户自托管实例（访问仍需鉴权）。`[有用][已知][不相关]` 使用一次性签名短链 `/f/{token}`（绑定 workspace、条目与单个动作，7 天有效，单次消费后作废），点击后写入 `Feedback` 与 `UsageEvent`。

#### 11.4.6 渠道适配器与可靠性

```python
class DeliveryAdapter(Protocol):
    def capabilities(self) -> DeliveryCapabilities: ...   # 格式、长度、交互按钮、Markdown
    def validate(self, channel_config) -> ValidationResult: ...
    def render(self, digest: Digest, privacy: PrivacyLevel) -> RenderedMessage: ...
    def send(self, message: RenderedMessage, idempotency_key: str) -> DeliveryReceipt: ...
```

| 适配器 | 优先级 | 说明 |
|---|---|---|
| SMTP 邮件 | P0 | T1 / T2 默认 |
| 通用 Webhook | P0 | 内置飞书、企业微信、钉钉、Slack 卡片模板 |
| Web Push（PWA） | P1（Phase 2） | 需自托管 HTTPS 与 Service Worker 适配，移出 Phase 1 防阻塞首发 |
| 私有 RSS / Atom | P0 | 带独立只读 token 的个人订阅源 |
| Markdown 每日文件 | P0 | 写入授权导出目录供 Obsidian 阅读，仅新建文件、永不覆盖 |
| Telegram / ntfy / Bark 等 | P1 | 社区适配器 |
| 个人微信号自动推送 | 明确不支持 | 平台限制，不做逆向或模拟 |

- **幂等与重试**：`release commit → outbox → DeliveryPlanner → send`，幂等键为 `workspace_id + (delta_id | notice_id | demand_id) + tier + channel_id`；失败指数退避重试 3 次后标 `failed` 并在 T2 汇报；同渠道连续失败生成 1 条待办。
- **打扰治理**：同一规则下 T0 连续 5 条被用户忽略或标「不相关」→ 生成待办建议「将该规则降为 T1」，**MUST NOT 自动静默重要规则**；T0 有用率目标 ≥ 70%（待验证）。
