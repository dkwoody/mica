# Mica V4.5 Final · 07-Mica-Studio

> 正文分章摘录，原章节编号不变。以 ../Mica_V4.5_Final_Design.md 为唯一实施规范。


## 24. Mica Studio：专业知识产出与创作体系

### 24.1 产品定位与边界

Studio 是 Mica 的**知识产出**支柱（涵盖对内工作产物与对外专业创作），不是通用写作工具，也不另建一套知识库。Engine 负责感知、获取、验证、积累与送达知识；Studio 利用知识资产对内产出调研备忘、方案对比、决策依据与专题讲义，对外产出深度文章与多渠道内容，并把新证据、使用谱系和可复用研究发现反馈至 Engine。对未启用创作画像的工程师/科研用户，Studio 默认进入「工作产物」，保证不写文章也能完整释放知识价值。

发起人兼具资深研发工程师、研发管理者、技术研究者与微博/微信公众号知识博主身份，因此个人实际场景是长期专业学习、研发应用与持续内容创作并存。应利用这一真实双重需求打磨产品，而非假定每一位用户都是博主。职业和领域仅用于初始配置，不构成创作资格限制。

| 创作类型 | 主要输出 | 特有要求 |
|---|---|---|
| 深度技术解析 | 技术原理、实现机制、架构图与工程约束 | 关键事实、单位与版本可追溯 |
| 技术综述/研究报告 | 多源综合、路线对比、问题与证据不足 | 条件对齐、独立证据、结论边界 |
| 方法论/实践复盘 | 原创方法、实验、可复用工程经验 | 区分作者实践、外部事实与推断；保密审查 |
| 学科知识讲解 | 定义、证明、反例或公开研究证据 | 领域规则与目标读者适配 |
| 知识传播短内容 | 微博、摘要、系列知识卡 | 不因压缩删去关键限定条件 |

非目标：营销文案批量生成、娱乐内容、自动追热点发帖、社交账号运营、刷量与增长作弊。专业创作的成功不是自动化程度越高越好，而是作者更高效地交付可信的知识成果。

### 24.1a 三种人机协同创作模式（P0）

| 模式 | 作者主导 | AI 职责 |
|---|---|---|
| AI 主动选题 | 选择、否决或合并候选；确定受众与结论边界 | 从知识增量、争议及已有作品空白提出有证据的选题 |
| 人主导创作 | 提供原始观点、工程经验、方法论、论证结构 | 补证、查漏、反证、梳理与语言优化；不替换作者观点 |
| 已有作品增强 | 导入有权使用的文章、选择修改范围 | 识别过期知识、核验、局部建议、渠道派生；保留历史版本 |

三模式共用 Project、Outline、Revision、Audit、MasterRelease 及权限体系；人工撰写无需 AI 授权即可工作，未运行核验不可标记为已审计。原创方法论或经验不是错误事实：可由作者确认并显式标识其性质，不强行要求外部论文背书；涉及第三方实证/规范/数值的断言仍需证据。AI 生成的推断不得伪装为作者原创，作者确认记录与事实证据分别管理。

### 24.1b 工作产物模板与一键入口（P0）

![图 19 Studio 工作产物默认首页](../assets/19-work-outputs.png)

为服务工程师、科研、医学与数学等非博主核心人群，Studio 在 P0 原生提供四类内部工作产物模板（复用 `Project / Outline / Revision / Audit / MasterRelease` 流水线，跳过外部渠道发布）：

| 产物模板 | 回答的问题 | 固定结构 | 特有门禁 |
|---|---|---|---|
| **调研备忘** Research Memo | 「X 技术现状如何？有哪些方案？」 | 结论先行 → 方案与机制 → 适用条件 → 证据 → 未知与风险 | 每条结论 MUST 标注适用边界 |
| **方案对比** Decision Matrix | 「A / B / C 哪个适合我的条件？」 | 对比维度 × 方案矩阵；每格绑定论断 + 证据 | 无证据格标 `unknown`；条件不同的格子标「不可比」，MUST NOT 硬比较输出优劣 |
| **决策依据** Decision Record | 「我们为什么选择 B？」 | 背景 → 选项 → 依据 → 风险 → **复核触发条件** | 复核触发条件绑定 `claim_refs`，自动接入 §25.4 活文档影响提醒 |
| **专题讲义** Study Guide | 「如何系统掌握这个主题？」 | 前置知识 → 学习顺序 → 核心概念 → 原文阅读清单 → 自测问题 | 阅读清单仅列合法可访问来源 |

P1 可扩展团队周报/领域月报、FAQ 问答集与新人上手手册。所有工作产物可结合所属 Focus 的 `constraints`（`local_only`）进行本地推演：私有语义推演**仅限已授权私有执行边界内模型**（含本地模型），无此类模型时降级为本地词法检索、原文引用、结构化条件比较、确定性计算与人工填写（缺项标 `unknown`，绝不偷发云模型）。内部产物 P0 支持导出 Markdown（引用自动转脚注）、HTML、打印 PDF；P1 支持 DOCX。**对外分享卡与可核验证据附录 MUST 从可公开分发的证据与公开上下文独立生成并经预检及人工授权；单纯删除 `local_only` 字段不构成安全脱敏，混合私有上下文且无法确认安全的产物仅允许内部定稿与授权本地文件输出**。

**一键进入工作产物**：(1) Knowledge Diff 卡片点击「评估对我的影响」→ 预填决策依据或调研备忘草稿；(2) 全局问答点击「整理成备忘」或先「保存为笔记」再升级；(3) 问题探针转为 `satisfied` 后点击「生成调研备忘」；(4) 工作关注（Focus）页点击「生成产物」；(5) Library 多选知识页点击「对比」→ 生成方案对比表维度草案。

### 24.2 独立创作画像 Creator Profile

个人知识画像决定收集什么；创作画像决定为谁写、如何表达、在哪发布。允许为不同专栏设置不同画像，并继承全局默认配置。

```yaml
creator_profile:
  enabled: true
  identity: 技术知识博主
  channels: [wechat_official_account, weibo, markdown_blog]
  audiences: [研发工程师, 技术专家, AI开发者]
  voice: 严谨、深入、结构化，优先解释原理与机制
  content_types: [technical_analysis, survey, engineering_method]
  language: zh-CN
  citation_policy: primary_sources_preferred
  figure_policy: evidence_bound
  publication_policy: human_approval_required
  style_sample_refs: []
  daily_ideas:
    enabled: true
    timezone: Asia/Shanghai  # 示例，继承工作区时区
    display_window: "08:30"  # 示例，可配置
    max_items: 5
    max_auto_runs_per_day: 1
    allow_history_synthesis: true
    excluded_topics: []
```

这是建议配置，不代表平台账户已连接。作者可主动导入有权使用的历史文章，从中提取风格摘要、常用结构、术语与专栏主题；原始作品与风格摘要分别保存。未经允许不将私有文稿发送给外部模型，不模仿未经授权的第三方身份，不将风格学习当作事实来源。

### 24.3 知识驱动选题与今日创作灵感（P0）

![图 06 Studio 默认首页：今日创作灵感](../assets/06-ideas.png)

选题来源包括：已发布知识 Delta、技术演进、明确知识冲突、同一领域不同技术路线、尚未解决的工作问题、作者历史作品覆盖缺口、用户直接输入选题。热点只作为信号，不是唯一价值依据。候选需给出知识关联、受众价值、新意、已有作品重复风险、证据就绪与预计研究成本。

| 评价因素 | 初始建议权重 | 解释 |
|---|---:|---|
| 专业相关性 | 25% | 与知识领域、创作画像、受众一致 |
| 知识与观点增量 | 25% | 相对已有知识/作品有实际新内容 |
| 证据就绪 | 20% | 核心问题已有可定位证据或可行补齐方案 |
| 受众价值 | 15% | 有明确问题、解释对象与实践价值 |
| 创作可行性 | 10% | 预算、材料、图表及时间约束 |
| 时效性 | 5% | 技术变化或适合当前传播的窗口 |

以上是建议值，非实测。缺少证据的高价值选题应进入“待研究”，不能被虚构证据提升就绪度。选题可收藏、忽略、合并、转工作需求、创建项目；系统不自动创建大量草稿，不自动公开发文。每个选题绑定基线 release、知识节点、变化事件及理由。历史文章已有覆盖时优先推荐续篇或更新，而非重复生成。

### 24.3a Studio 默认首页与每日主动生成

**产品契约**：启用 Studio 后，每天主动提供值得创作的专业选题，用户不需要先发起聊天或手动搜索。默认每日 3–5 个是注意力预算上限建议（可配置为 0–10 条；0 表示暂停自动推荐），不是产量承诺；无高价值选题则输出 0 条。日历日期按工作区时区计算，支持配置执行窗口和手动刷新。创作画像可独立选择领域、专栏、受众、渠道、创作类型与深度，不强制每个领域每天都有选题；知识库的领域权重不直接等同于创作排序权重。

Studio 首页上方显示「今日创作灵感」「正在创作」「待发布作品」，计数分别来自当前日批次的可展示推荐、活跃项目与已定稿待人工导出的/待发布作品（同一母稿多渠道不重复计数，渠道状态可下钻）。下方主区为今日推荐，按价值与证据状态分组；提供日期、领域、专栏和证据就绪筛选，以及「刷新灵感」「历史灵感池」「自己创建选题」。推荐卡展示选题标题、创作角度、为什么值得写/为什么现在写、可复用知识、已知证据缺口、预计研究成本档位和相似历史作品。核心操作为「开始创作」「深入研究」「收藏」「不感兴趣」「查看依据」。读者、领域、来源与示例分数不得伪装为真实运行结果。

| Studio 二级入口 | 主要内容 | 优先级 |
|---|---|---|
| 今日创作灵感 | 默认首页、每日精选、快捷研究和自定义选题 | P0 |
| 历史灵感池 | 按日期回看、收藏、待研究、已转项目、忽略、筛选与去重 | P0 |
| 创作项目 | 三种创作模式、研究、编辑、版本、审计 | P0 |
| 我的产出/作品 | 不可变母稿（工作产物 + 专业作品）、证据附录、渠道稿、系列作品；活文档影响提醒 P0 基础版 / P1 增强 | P0 基础/P1 扩展 |
| 发布中心 | 公众号预览导出、渠道状态与人工授权 | P0 基础 |
| 创作画像 | 受众、风格、领域、选题频率、预算、排除主题 | P0 基础，设置入口 |

### 24.3b 生成流水线、证据与成本

```mermaid
flowchart TD
 A[Engine 已提交 Delta / 每日截止窗口 / 用户刷新] --> B[冻结知识基线与创作画像版本]
 B --> C[读取可授权已发布知识、历史素材与作品]
 C --> D[候选选题聚合与原创角度构建]
 D --> E[同题去重、已发表/忽略过滤]
 E --> F[专业价值、证据就绪与研究成本评估]
 F --> G[安全过滤及 Top-K 精选]
 G --> H[原子提交每日灵感批次]
 H --> I[Studio 首页 / Today 精选 / 历史灵感池]
 I -->|收藏或反馈| J[个性化排序]
 I -->|深入研究| K[有界 Demand]
 I -->|作者确认| L[CreationProject]
 K --> M[Engine 新证据提交]
 M --> N[重新评估原选题，不自动建立项目]
```

默认由 Engine 的已提交知识 release 完成事件唤醒每日调度，达到配置的展示窗口即冻结当前可用知识基线，不等待所有采集任务成功。窗口后新证据进入下一批次或显式刷新，避免每条 Delta 都触发一次高成本生成。即使没有当日 Delta，也可从历史知识、未覆盖主题、对比研究和作者作品空白中发现选题；必须标注「历史知识综合」而不是虚构今日新发现。候选依据仅来自用户授权的资料与可核验的 release 引用；未核验争议/作者观点只能作为研究问题，不能包装成既定事实。默认不进行新的网络获取；用户触发深入研究才提交有界 Demand，经权限和预算审批后进入 sidecar。复用 SQLite、现有 editorial 调度和知识索引，不建设独立服务、独立 LLM 流水线或第二知识库。

选题价值沿用 24.3 的六因素评价，并保留分项及解释、配置版本和模型版本；评分仅是排序信号。证据就绪度是初步列出的核心问题中已有可核验、条件一致支持的必需论点占比（可按显式权重）；尚未形成论点清单时为 unknown，禁止凭模型自信度伪造百分比。核心证据缺失但价值较高的选题可标「待研究」，不作为可直接定稿的内容。正式创作后以内容契约中的实际必需论点重新计算，选题评分不替代 Verification Gate/S4。许可、保密、严重事实冲突与无支撑事实断言须按相应策略阻断或去掉违规内容。用户反馈只影响创作推荐，不删除知识、不改变事实可信状态。

### 24.3c 历史灵感池与去重反馈

![图 17 历史灵感池](../assets/17-idea-history.png)

每日列表是历史灵感池的日期视图，而不是另一份选题库；Idea 保持稳定 ID，每次展示记录 IdeaAppearance / run_id、local_date、rank 和当时的解释。优先采用已有 Idea 对象与轻量展示关系，不要求为每次展示复制整份文章或证据。未选择但有价值的灵感留在历史池；收藏不受普通未采用候选清理影响。默认历史显示最近 30 天（可配置分页，旧条目不因显示窗口消失）；默认未收藏、未使用且无依赖的候选 90 天后可进入第31章 GC 候选，历史作品/项目或仍被引用的依据不可普通删除。忽略记录保留最小去重信息，可配置恢复周期。

去重先按稳定主题键（领域、核心问题、创作角度）和源/Claim 引用筛选，再对近似语义进行比较；同时与已推荐灵感、在创项目、已定稿作品比较。对同题新角度、真实重大知识增量或旧文章更新，应更新已有 Idea 的推荐版本或产生关联的续篇/更新选题并说明原因；相同知识基线及角度不能每日换标题重复推荐。收藏、忽略、已转项目、待研究与证据过期为不同维度：收藏是独立标志，研究状态与项目关联可并存，不强行构造互斥状态。忽略后默认不再推荐，除非用户撤销或有显著新证据并明确提示；项目创建后不自动再次创建草稿。

### 24.3d 调度、失败与交互状态

批次状态 `queued → running → succeeded / partial / failed / cancelled / skipped`；`succeeded` 可有 0 条，须区分「无符合条件的选题」「知识源覆盖不完整」「预算耗尽/模型不可用」「Studio 已暂停」与「尚未生成」。保留最后成功批次的历史日期，不能将昨日选题伪装为今天新推荐。部分成功展示可用选题并注明知识基线和未处理范围；失败保留收藏与既有项目，允许手动重试。无 LLM 模式仍能管理历史灵感和手工新建选题，不声称自动选题成功。

自动批次幂等键 `workspace_id + creator_profile_id + local_date + trigger=scheduled`；固定知识 release、画像 revision、policy revision 和时区写入 run；同键重试复用原 run，不产生重复卡片。手动刷新使用独立 request_id，用户知情的预算内重新计算，按同一 Idea 稳定 ID 合并并保留历史展示，不覆盖既有项目。跨时区或画像配置变动仅作用于后续已授权执行，取消旧任务不得复活已撤销权限。输出批次及展示项以短事务提交，失败回滚展示关系，已成功的原始 Idea 不重复创建。多窗口仅一个自动任务租约；用户暂停只停止新自动任务，手工创作可用。今日页摘要读取同一批次，SSE 在提交后通知，不重复生成。

### 24.4 从选题到知识研究与创作

```mermaid
flowchart TD
    D[已发布知识变化 / 用户选题] --> I[创作灵感]
    I -->|用户选定| P[创作项目与内容契约]
    P --> O[提纲与关键论点]
    O --> G[证据覆盖与缺口]
    G -->|缺证| R[Demand: 专项知识获取]
    R --> K[Engine 核验及发布]
    K --> G
    G -->|证据就绪或明确局限| W[母稿与技术图表]
    W --> A[独立审计]
    A -->|未通过| W
    A -->|通过| F[用户定稿]
    F --> B[知识库派生成果回流]
    F --> C[渠道派生 / 预览 / 导出]
    C -->|独立人工授权| E[外部发布或人工粘贴]
    B --> D
```

内容契约包含主题、目标读者、文章类型、预期深度、语言、目标长度（可选）、主要论点、不可披露范围、证据要求、渠道、预算和停止条件。每个大纲章节定义必需回答的问题及证据要求。证据就绪度按已覆盖且支持的必需论点计算；区分完整、部分、冲突、无公开资料。对不足项生成 Demand，交由 Engine sidecar 获取；Studio 不自行绕开采集与隐私边界。不可能补齐时建议缩窄论点或明确未知，不无限研究。

### 24.5 Studio 界面与操作规范

![图 07 多专题创作工作台](../assets/07-studio.png)

Studio 默认入口按创作画像分流：未启用创作画像时默认进入 24.1b 工作产物页，已启用创作画像时默认进入 24.3a 今日创作灵感首页；用户选择项目后打开下图编辑工作台。编辑工作台复用全局顶部导航与窄图标轨道。桌面按需展开左侧项目大纲及证据就绪面板、中央编辑器和版本标识、右侧知识取证/配图/审计/事件抽屉；大纲属于项目上下文而非全局左侧菜单。保留 V1.0 多专题 Tab、独立版本树、双栏 Diff、协作问答、图表管理和定稿前预检；不同项目同时打开但执行并发受实际资源与预算限制。用户可切换沉浸式写作，隐藏两侧面板。

| 交互 | 结果与状态 |
|---|---|
| 今日卡片 → 用于创作 | 保留知识 ID、release、根证据，建立选题或添加素材 |
| 今日灵感 → 新建项目 | 作者确认文章/报告/讲解模板，生成可编辑内容契约；重试返回同一项目，保留 Idea 与证据版本引用 |
| 今日灵感 → 深入研究 | 先显示缺证项、预算和停止条件，确认后创建/关联 Demand；返回后更新原 Idea 的证据状态，不自动定稿 |
| 收藏 / 忽略 / 恢复 | 即时持久化；历史池可查看与撤销；不修改知识事实 |
| AI 生成大纲 | 建立大纲版本及每节论点/证据需求，用户可重排 |
| 证据不足 → 补齐 | 创建 Demand，展示预算、进度与返回证据，用户可暂停 |
| 插入证据 | 插入稳定引用，不将整份未授权原文复制到文章 |
| 编辑/AI 改稿 | 新草稿版本或明确 diff；不得无提示覆盖人工修改 |
| 图表 | 添加图表 spec、概念图标记、数据来源、替代文本与许可 |
| 提交审计 | 固定稿件和证据快照；展示各维度及阻断项 |
| 定稿 | 仅在匹配当前版本的审计与预检通过后允许用户确认 |
| 发布中心 | 基于不可变母稿派生渠道稿、预览、导出或授权发送 |

错误状态：模型不可用时保留手动编辑及已有证据；证据快照失效时提示重检；基线变化展示旧/新版本差异；审计失败定位段落与依据；导出失败不影响母稿；外部发布结果未知时禁止盲目重试。

### 24.6 个人案例与跨领域创作

| 专栏 | 候选选题（示意） | 对知识库的反向贡献 |
|---|---|---|
| 下一代数据中心交换技术 | 迈向 200T：交换芯片架构瓶颈与挑战 | 交换 Fabric、缓存、功耗、互联的技术比较与开放问题 |
| 交换机软件工程 | 从 SDK 到 SAI：智算网络的软件抽象挑战 | 接口版本、能力映射、资源管理与工程实现知识 |
| AI 工程学 | 从 Prompt 到 Harness：如何通过工程机制提升研发可靠性 | 四层方法论、执行反馈、测试评价、明确可公开的实践经验 |

文章为候选，不代表真实技术结论已经获得证据。发起人私有研究资料与公开知识专栏分离，企业内部项目、规格、未公开专利、代码和客户信息不得自动进入外部搜索及公开文章。医学、数学、软件等领域使用相同项目模型，仅替换领域提取 Schema、事实核验规则、受众及渠道配置；医学内容必须区分研究与诊疗建议，数学内容须核对定理前提及证明状态。

## 25. 可信创作、独立审计与版本治理

### 25.1 母稿与事实清单

母稿 Master Article 为可复用的语义主稿，采用 Markdown 正文及结构化元数据，不以微信公众号 HTML 为权威源。记录作者确认的原创观点、外部事实、来源报告、综合推断及假设。每个关键事实引用 Claim/Evidence ID 与 release；引用源必须追溯根原文而非 Mica 自己生成的摘要。技术图表记录 `figure_id`、spec、数据来源、生成方式、适用范围、许可证和 alt text。概念图明确标注示意；数据图禁止捏造缺失数值。

| 内容类型 | 验证方式 |
|---|---|
| 规范性事实 | 标准版本、章节与实际条文；区分草案/正式版 |
| 性能参数 | 单位、工况、配置、口径、来源与比较条件 |
| 论文结论 | 作者报告与独立复现分别表述 |
| 原创经验 | 作者确认；不把内部实践假作公开证据 |
| 推断/预测 | 明确假设、依据和不确定性 |
| 技术插图 | 文字事实对齐；图表数据与来源一致 |

### 25.2 审计设计：保留 S4，增强事实门禁

复用 V1.0 独立审计会话（无撰稿历史，输入内容契约、固定母稿版本、配图 spec 和 `valid_only=true` 的只读取证工具）。隔离降低上下文偏差，不保证模型绝对独立或判断正确。事实核验采用确定性引用/格式校验与语义支持检查结合，高风险结论引入人工审核。

| 维度 | 检查内容 | 门禁性质 |
|---|---|---|
| 事实准确性与证据 | 引用真实、支持关系、版本与数值 | 关键错误硬阻断 |
| 技术严谨性 | 原理、条件、机制、技术对比 | 重大错误硬阻断 |
| 逻辑结构 | 论点、论据、结论关系 | 质量评分 |
| 表达质量 | 专业深度、可读性、作者风格 | 质量评分 |
| 原创性与知识增量 | 非简单拼接、合理引用、对已有作品的增量 | 版权风险阻断；其余质量评分 |
| 文图一致性 | 图表、架构图、单位、文字对齐 | 关键图表错误阻断 |
| 公开合规 | 私有信息、版权、许可证、授权渠道 | 硬阻断 |

现有四维评分体系保持兼容，可将新增检查映射到旧四维并新增独立门禁列表；原文 8.0 阈值作为建议兼容默认，不能抵消任何硬阻断项。审计输出包括 `finding_id`、severity、位置、问题、根证据、修订建议、模型与规则版本。AI 不自动关闭未验证发现；人工处理必须留痕。正式公开发布前始终由作者确认。对关键硬阻断不可简单点“忽略”，应补证、删除或改写为可支持表述，再复核。

![图 15 独立审计与修改闭环](../assets/15-audit.png)

Studio 调用统一 Verification Gate 的 Studio Publication Policy；事实核验结果与写作评分分开。审计不得看到生成过程或此前评分；只接受固定版本的正文、图表、内容契约与授权证据。作者通过建议/差异应用修改；任何语义变化或证据撤回均使相关审计失效。渠道适配后的事实清单须与母稿重新比对，不能仅依赖母稿已通过。

### 25.3 版本与回流

- 项目状态与文稿版本分开：`idea → researching → drafting → reviewing → ready → finalized → archived`，允许退回修改；外部发布状态独立。
- 草稿保存、AI 修改和审计固定版本使用不可变 `Revision`；每次审计绑定稿件哈希、图表版本、关键事实和证据基线。
- 审计完成后若稿件、图表或关键证据变更，原审计失效，按影响重新审计；只有纯排版且不改变语义的修改可走有限预检。
- 知识库定稿生成不可变 `MasterRelease`，并以派生文档通过 outbox 回流 Mica 自有知识库；不得提升为独立一手证据。新发现的技术陈述走 Engine 编译门禁。外部导出是独立可选任务。
- 外部发布失败或渠道无授权不回滚已经确认的母稿与知识发布。用户可以导出私有作品，但公开导出必须经过公开范围审查。

### 25.4 活文档守卫：已定稿成果的持续影响提醒（P0 双锚点版 + P1 增强）

![图 24 活文档成果影响提醒](../assets/24-impact.png)

保存每份已定稿成果（工作产物与对外作品）所依赖的知识页章节、关键结论、根来源族及 release。这是让「知识主动到来」与「让知识创造价值」长期保持一致的关键机制。

**P0 基础版（双锚点确定性反向索引：在已记录的明确依赖与测试覆盖范围内确定性检测，P04 修正）**：
1. 定稿生成 `MasterRelease` 时写入反向索引 `output_claim_ref(output_ref, page_section_ref, claim_id, source_family_id, key, release_id)`。其中 `key = true` 来自事实清单中的关键事实标记（§25.1）或 Decision Record 的「复核触发条件」（§24.1b）。
2. **Delta 显式指向 + 无 Delta 证据撤回反查（MUST）**：
   - 凡类型为 `UPDATE / SUPERSEDE / CONTRADICT` 的 Delta，编译层 **MUST** 显式携带 `target_page_section_id`、`source_family_id` 及（若命中既有关键结论）`target_claim_id`（即使新规范生成了新 `claim_id`，仍须保留对旧 `target_claim_id` 的显式指向），按 `{claim_id, target_claim_id}` 并集及 `key = true` 绑定的 `(page_section_ref, source_family_id)` 匹配 `output_claim_ref`；
   - **证据撤回/撤权直查**：当发生证据撤回、许可撤销或已确认失效时，即使不存在常规 `UPDATE / SUPERSEDE` Delta，系统亦须复用既有 `Claim / Evidence / release` 依赖关系，按 `evidence_id / artifact_id` 反查受影响 Claim 与 `output_claim_ref` 并生成幂等 `ImpactNotice`；
   - 未知跨来源隐式语义关联不作全覆盖保证，不新增全库扫描或复杂图谱。命中后按严重度分级送达：
   - `key = true` 且为 `SUPERSEDE / CONTRADICT / 证据撤回` → **高严重度**：T0 即时送达 + 进入统一待办；
   - `key = true` 且为 `UPDATE` → **中严重度**：进入统一待办；
   - `key = false` → **低严重度**：仅在 T2 每周回顾中汇总。
3. 支持用户动作：查看变化 ｜ 生成续篇或修订稿（复用「已有作品增强」模式）｜ 标记「仍然有效」（MUST 填写理由，同一 Delta 不再重复提醒）｜ 忽略。**MUST NOT 自动改写已定稿或已公开文章**。

**P1 增强**：结合适用条件精确过滤减少误报、生成段落级修改建议，并在渠道不允许原地更新时辅助发布勘误或关联续篇。

## 26. 多渠道知识传播与发布中心

![图 08 多渠道发布中心](../assets/08-publish.png)

### 26.1 一次创作，多渠道派生

`MasterRelease` 是唯一内容母版；`ChannelVariant` 是特定受众和渠道的可编辑派生版本，每个绑定母稿版本与事实清单。渠道稿不能静默修改关键结论、数值及限定条件；缩短文章时允许省略完整论证，但不得把猜测变为事实。任何新增事实需独立取证和审核。各渠道样式模板可配置，排版不应污染母稿。

| 渠道 | 首发策略 | 输出 |
|---|---|---|
| 微信公众号 | P0，优先保留已有工作流程；验证真实账号权限 | 图文预览、可复制 HTML、图片资产、引用清单；若授权接口可用再启用草稿/发布 |
| 微博 | P1 渠道派生，首发可手动复制 Markdown/纯文本 | 短内容、主题串、链接、图片与关键限定条件 |
| 个人博客 | P0 通用导出 | Markdown、图片、元数据、稳定引用 |
| 知乎、LinkedIn 等 | 按社区需求插件化 | 渠道专属渲染及可选人工发布 |

V1.0 产品文档将微信/飞书独立适配器列为 M4 进行中；用户明确第一代已以公众号创作为核心场景。两者并不证明已具备公众号 API 直接发布能力。首发要先检查现有实现，区分创作、排版、人工导出、草稿上传和正式发布；各渠道的具体 API、权限、账号类型、审核要求与现行规则须实际核验。本设计不声称已接入任何账号，不绕开平台限制。

### 26.2 微信公众号体验规范

- 预览包含标题、摘要、封面、作者、正文、图表、引用及版权说明；窄屏模拟公众号阅读宽度，技术表格提供移动可读排版。
- 输出为安全的 HTML/Markdown 与独立图片目录；CSS 使用经目标平台验证的安全子集，禁止脚本、外链追踪和隐式远程资源；公式/代码/表格提供兼容降级与可读替代。
- 支持复制排版及下载发布包。真实账号中验证复制、图片上传、公式、链接、代码和表格表现；无法保证平台保留全部样式时明确标注。
- 若已有合法 API 适配能力，可上传素材或创建草稿；正式发送必须预览指定版本、选定账号、显示可见范围及执行后果，再独立人工授权。API 不可用时明确标记人工发布，不以“已导出”冒充“已发表”。
- 保护公众号/微博凭据，渠道 token 在服务端存储，单独 scope、可撤销；禁止共享至配置包或模型上下文。

### 26.3 渠道适配器接口

```python
class ChannelAdapter(Protocol):
    def capabilities(self) -> ChannelCapabilities: ...
    def validate(self, channel_config, policy) -> ValidationResult: ...
    def render(self, master_release, variant, template) -> RenderedPackage: ...
    def preflight(self, package, publication_policy) -> PreflightResult: ...
    def export(self, package) -> ExportReceipt: ...
    # 下列操作仅在能力、授权和实现均验证通过时开放
    def create_draft(self, package, approval, key) -> DraftReceipt: ...
    def publish(self, draft_ref, approval, key) -> PublishReceipt: ...
    def reconcile(self, remote_ref, key) -> PublishReceipt: ...
```

接口为逻辑设计；`render/export` 不产生外部发送副作用。渠道声明是否支持草稿、发布、状态查询、更新或删除；不支持时 UI 隐藏相应动作。授权记录绑定账号、内容哈希、渠道、动作和有效期，母稿变化后重新审批。外部请求超时后按渠道能力查询状态；不能确认是否发送时进入 `unknown` 并要求人工核对，防止重复公开发布。

### 26.4 渠道状态模型

```text
variant_draft → rendered → preflight_passed → approved
            → exported（人工路径，可由用户记录 published_manually）
            → remote_draft → publish_requested → published_confirmed
                                               → failed / unknown
```

`published_manually` 是用户声明，`published_confirmed` 是渠道回执确认，不混淆；编辑或撤回依渠道可用性和人工授权处理，不删除历史审计与知识版本。发布包 manifest 记录文章、渠道、母稿与派生稿版本、内容哈希、文件、引用、生成时间及审查状态。

## 27. Studio 数据契约、任务与开源验收

### 27.1 新增逻辑对象（先复用，非强制新建表）

| 对象 | 关键字段 | 归属 |
|---|---|---|
| CreatorProfile / Series | audience, style, channel_refs, domain_refs, policy_ref | Mica 配置 |
| Idea | id, workspace_id, creator_profile_ref, topic_key, title, angle, origin_delta_refs, knowledge_refs, evidence_refs, baseline_release, novelty, score_breakdown, readiness, gaps, reason, estimated_cost_band, revision, lifecycle, saved, research_ref, project_ref | Mica 工作层；独立于知识发布 |
| IdeaBatch（复用 TaskRun 或轻量扩展） | id, profile_revision, policy_revision, local_date, timezone, baseline_release, trigger, idempotency_key, status, coverage, reason, usage, created_at, completed_at | Mica editorial 运行层 |
| IdeaAppearance | batch_ref, idea_ref, idea_revision, rank, reason_snapshot | Mica 历史展示关系；不复制证据内容 |
| IdeaFeedback（复用 Feedback） | idea_ref, actor, action, reason, revision, time | Mica 工作层；收藏/忽略/恢复/不相关/重复等 |
| CreationProject | brief, domains, **outlet(internal/external)**, **artifact_type(memo/matrix/decision/guide/article/...)**, **review_triggers**, idea_ref, outline_ref, budget, state | 复用现有 topic/project |
| OutlineRevision / SectionRequirement | questions, required_claims, evidence_refs, readiness | Mica 工作层 |
| ArticleRevision | parent, body_ref, hash, author, claim_refs, figure_refs | 复用现有版本树 |
| FigureSpec | type, asset_ref, data_refs, license, alt_text | 复用现有配图管理 |
| AuditRun / Finding | revision_hash, evidence_release, rule_version, verdict, severity, locator | 复用现有审计 |
| MasterRelease | revision_ref, audit_ref, content_hash, knowledge_receipt | Mica + 权威知识发布引用 |
| ChannelVariant | master_ref, channel, body_ref, hash, status, claim_refs | Mica 工作层 |
| PublicationApproval | actor, account_ref, action, content_hash, expires_at | Mica 安全层 |
| PublicationRecord | variant_ref, mode, idempotency_key, remote_ref, receipt, state | Mica 发布 outbox |
| OutputClaimRef | output_ref, page_section_ref, claim_id, source_family_id, key, release_id | Mica 双锚点反向索引（定稿时写入） |
| ImpactNotice | knowledge_delta_ref, master_ref, affected_claims, severity, valid_reason, status | Mica 工作层 |

所有 ID 作用域在 workspace 内；草稿与正式知识物理/逻辑隔离。母稿与发布知识页引用关系固定，可追溯而非双写两个可独立编辑的权威版本。旧专题的 `general/featured/active/published` 漏斗映射至灵感/研究/创作/定稿，不将该状态强行迁移成所有领域的生命周期。

### 27.2 API 补充

以下为 `/api/v1` 逻辑接口，实际兼容旧 API；写接口鉴权、版本、幂等和错误行为遵循第 17 章。

| 方法与路径 | 功能 |
|---|---|
| GET/PUT `/creator/profile` | 创作画像及策略 |
| GET/POST `/studio/ideas` | 历史池查询（date/domain/series/saved/lifecycle/research_state/cursor）与用户手工新建 |
| GET `/studio/ideas/today` | 当前工作区日期的批次状态、基线、覆盖、精选、项目及待发布计数；不触发生成 |
| POST `/studio/idea-batches` | 手动刷新（request_id、可选 scope）；返回 202 + run_id，校验预算、权限、幂等 |
| GET `/studio/idea-batches/{id}` | 查询生成状态、已提交结果、失败原因、成本和覆盖 |
| PATCH `/studio/ideas/{id}` | 收藏、忽略、恢复、角度修订；If-Match 防止覆盖作者修改 |
| POST `/studio/ideas/{id}/research` | 预算及权限确认后创建/关联补证 Demand |
| POST `/studio/ideas/{id}/promote` | 创建/关联创作项目；同操作键不重复创建 |
| GET/POST `/studio/projects` | 项目及内容契约 |
| POST `/studio/projects/{id}/outline` | 生成或修订大纲 |
| POST `/studio/projects/{id}/research` | 建立有界补证 Demand |
| GET/POST `/studio/projects/{id}/revisions` | 版本树与保存草稿 |
| GET `/studio/projects/{id}/diff` | 版本比较 |
| POST `/studio/revisions/{id}/audit` | 固定版本独立审计 |
| GET `/studio/audits/{id}` | 审计发现与门禁 |
| POST `/studio/revisions/{id}/finalize` | 用户定稿及回流 outbox |
| POST `/studio/masters/{id}/variants` | 渠道派生 |
| POST `/studio/variants/{id}/preflight` | 渠道兼容性与内容核验 |
| POST `/studio/variants/{id}/export` | 本地导出，不发送 |
| POST `/studio/variants/{id}/approve` | 指定账号、内容及动作授权 |
| POST `/studio/variants/{id}/publish` | 仅已验证能力及明确授权时发送 |
| GET `/studio/publications/{id}` | 回执及状态，包括 unknown |
| GET `/studio/impact-notices` | 已定稿成果影响提醒（P0 基础版 / P1 增强） |

SSE 扩展：`idea.proposed`、`idea.batch_completed`、`idea.batch_failed`、`idea.updated`、`research.gap_found`、`research.completed`、`revision.saved`、`audit.completed`、`audit.invalidated`、`master.finalized`、`variant.rendered`、`publication.confirmed`、`publication.unknown`、`article.impact_detected`。只发出已实际提交的状态，不用流式文本推断操作成功。

#### 27.2a 灵感 API 最小返回示例（示意，非实际运行）

```json
{
  "local_date": "2026-11-27",
  "timezone": "Asia/Shanghai",
  "batch": {"id": "ib-demo", "status": "partial", "baseline_release": "rel-demo", "coverage": "partial", "reason": "部分来源尚未完成"},
  "counts": {"ideas": 1, "active_projects": 4, "unpublished_masters": 2},
  "items": [{"id": "idea-demo", "revision": 1, "title": "多 Die Fabric 的调度取舍", "origin": "history_synthesis", "readiness": {"status": "unknown", "covered": null, "required": null}, "knowledge_refs": ["kp-demo"], "saved": false, "research_state": "not_started", "project_ref": null}]
}
```

无新选题时 `items=[]` 且真实 batch 状态/原因明确；没有运行时 batch 为 null。GET 不触发模型调用。所有列表工作区隔离、分页、证据读取逐次授权；API 版本按 Phase 0 实际接口映射冻结。

### 27.3 任务、资源与并发

`editorial` 运行每日/手动灵感批次、选题、提纲、起草、审计及渠道渲染；每日自动灵感设置独立可配置次数、候选数、Token/成本上限（共享全局预算，不挤占作者主动任务），默认每日一次，失败按有界重试策略处理。`sidecar` 运行研究补证与知识发布。跨泳道通过 Demand/ReleaseOutbox 事件协调，不能长事务等待远程任务。每次调用受全局预算、项目预算和当前授权约束；用户暂停采集不必暂停手工创作。作者修改稿件时，旧审计任务可以完成但结果绑定旧版本，绝不能作为新稿定稿许可。失败任务有检查点；发布动作有独立幂等键与未知结果对账，不能自动重复发文。

### 27.4 Studio 首发质量门禁

| ID | 场景 | 通过条件 |
|---|---|---|
| S01 | 存量项目迁移 | 原有专题、论文、草稿、版本、配图、审计及知识引用可访问，计数与稳定 ID 对账 |
| S02 | 今日创作灵感（P0）与历史池 | 每日自动批次、手动刷新、证据关联、去重、历史/收藏/忽略、空态/失败、补证与幂等转项目均通过 S02a–S02h；无强制创作 |
| S03 | 研究补证 | 缺口产生有预算的 Demand，实际证据回流，失败/不足明确 |
| S04 | 编辑与版本 | 人工修改不被静默覆盖；多项目隔离、Diff 和回滚通过 |
| S05 | 引用与图表 | 引用原文定位正确、示意图标注，关键数值与文字一致 |
| S06 | 审计阻断 | 假引用、事实错误、重大冲突及保密风险阻断；改稿使旧审计失效 |
| S07 | 定稿回流 | 母稿与知识页派生关系正确、重试幂等、不形成虚假独立证据 |
| S08 | 公众号输出 | 真正生成可复制 HTML/图片包并验证预览；不支持的样式明确降级 |
| S09 | 发布安全 | 无授权不外发；账号/稿件变化使授权失效；超时不盲目重发 |
| S10 | 通用性与可选性 | 不启用 Studio 的用户可独立运行 Engine；至少一个非工程领域完成可信创作测试 |

#### 27.4a S02 子测试（不增加总门禁数量）

| 子测试 | 输入/操作 | 验收结果 |
|---|---|---|
| S02a | 配置时区/窗口、Engine 完成、重复调度/重启 | 自动生成一次；同日幂等，Today 与 Studio 数据同源；未启用不生成 |
| S02b | 0 条合格、部分来源失败、模型失败、预算耗尽 | 空态与失败明确区分，不凑数，不冒充今日结果；历史仍可访问 |
| S02c | 同题同证据、历史已发表、用户忽略 | 去重；真实重大新知识才推荐更新/续篇并说明依据 |
| S02d | 缺证选题、无论点清单、私有证据撤权 | 待研究或 unknown；无虚构证据百分比；不外泄，不自动发布 |
| S02e | 收藏、忽略、撤销、按日期/领域查询 | 跨重启持久化，历史分页一致；收藏不被普通 GC 删除 |
| S02f | 手动刷新并发、同一选题重复转项目 | 预算受控，稳定 Idea 合并，操作幂等；无重复项目、无覆盖人工修改 |
| S02g | 点击深入研究，补证完成或失败 | Demand 有界、权限与预算明确；证据状态更新，失败/不足可见；不自动定稿 |
| S02h | 新未知专业画像，且无外部知识库连接 | 同一内核能从本地已发布知识产生可回溯灵感；不能依赖 awiki、Obsidian、OKF 或硬编码领域 |

开源核心按红线与阶段验收门禁（G / B / S / V）验收；外部自动发布、B03/B07/B09 能力认证及 P1 段落级修改建议不阻塞核心发布与人工导出。创作评测记录灵感有效率（作者认可的推荐/已评价推荐）、重复推荐率、收藏/研究/转项目率、无合格选题日数、单条有效灵感成本、事实支持率、关键错误、修改次数、选题至母稿时间、渠道输出和知识复用；不以推荐量或转化率强制作者创作。相同主题/深度/预算对照，不以字数或阅读量作为质量指标。
