# Mica 知识源目录配置化设计（catalog.d）

- 日期：2026-12-03
- 状态：**v1 已实施上线（2026-12-03）**——24 领域 / 69 源按 D.4 目标划分落地（用户已拍板），双层 TOML + 加载器 + 测试 + 前端大类分组均已部署；门禁为 warn-only 路线图（v1 基线缺口集冻结在 `backend/tests/test_catalog_loader.py`）
- 关联：`mica_v5_1_taste_sleep_loop_spec.md` 附录 D（D.1 三步动线、D.2 零 Token 匹配规则留在原处）；**原 D.3 / D.4 / D.5 已整体并入本文档附录 A / B / C**
- 影响代码：`backend/mica/knowledge/catalog.py`（重写为 loader），`backend/mica/knowledge/catalog.d/`（新增数据目录）

---

## 1. 背景与问题

当前 16 领域 / 39 源的内置目录以 Python 字面量硬编码在 `catalog.py`（约 500 行）。附录 D.4 的缺口审计显示还需补入约 30 个学术/专业站点，继续往字面量里插行不可持续。「写死在代码里」实际是三个不同的问题，本设计分别对准：

| # | 真实问题 | 现状表现 |
| :-- | :-- | :-- |
| P1 | 策展 ergonomics 差 | 加一个源 = 在 500 行字面量中插行；diff 噪音大；无字段校验；条目无身份（源没有 `id`，无法单独引用/覆盖/停用） |
| P2 | 不可扩展 | 用户与社区不动代码就无法补目录；对本地优先的个人工具而言这本该是天然能力 |
| P3 | 质量无门禁 | 目录清单（附录 A）为手写，与代码存在漂移风险；缺口审计的验收标准（每专业领域 ≥1 课题级源 + ≥2 期刊/会议目录）只是文字，无可执行检查 |

配置文件解决 P1、P2；**校验器 + 门禁测试**解决 P3。三者缺一不可。

## 2. 目标与非目标

**目标**

1. 目录数据全部移出 Python 代码，成为带 schema 校验的数据文件；补源从代码 PR 变成数据 PR。
2. 用户层覆盖：不重启、不改代码即可加领域 / 补源 / 改字段 / 停用条目。
3. 迁移零行为变化，且有测试证明（快照平移）。
4. D.4 验收标准变成会在 CI 变红的断言。

**非目标（明确不做）**

- ❌ 远程目录 / 在线更新目录——违背本地优先原则，引入网络依赖。
- ❌ 目录管理 UI——机制先行；UI 等真需求出现再做，且届时 UI 应**写 TOML 文件**（文件仍是用户层唯一真源），而非另开 DB 通道。
- ❌ 密钥进目录——Tavily 等 API Key 走现有配置存储。
- ❌ 移动 `MAX_SOURCE_CANDIDATES`、stage limits——数值调优继续走 `discovery_limits` 的 DB 覆盖通道（`catalog.py` 经 `read_stage_limits` 读取 `max_sources`，该逻辑不变）。
- ❌ 保留 `_general_domain()` 生成器作为「TOML 编译器」——8 个通用领域直接物化为纯数据，数据就该是笨的。

## 3. 现状事实盘点

设计依据以下经核对的事实（2026-12-03，`catalog.py` @ a1f2398）：

**数据与逻辑的边界**

| 属于数据（移入 TOML） | 属于逻辑（留在代码） |
| :-- | :-- |
| 领域：`id/name/aliases/keywords/exclude_keywords/description/group` | 零 Token 匹配算法（NFKC + casefold 归一、别名精确命中，`_match_catalog_entry`） |
| 源：`title/url/adapter/interval_hours/keywords/reason` | Google News 兜底候选生成（`query_disclosure` 按用户输入运行时拼装） |
| 8 个通用领域（`_general_domain` 物化） | 适配器实现与注册表（`sources.py:38` `ADAPTERS`，5 种：`rss/web/academic_arxiv/git_releases/tavily_search`） |
| | `match_workspace_catalog` 的 `max_sources` 截断（DB limits 通道） |

**调用方（兼容面）**

```
backend/mica/knowledge/profile.py     → MAX_SOURCE_CANDIDATES
backend/mica/api/workspace.py         → MAX_SOURCE_CANDIDATES, match_workspace_catalog
backend/mica/api/sources.py           → list_catalog_domains, match_workspace_catalog
```

无人直接 import `DOMAIN_CATALOG` / `GENERAL_CATALOG`（模块外零引用，已核对）。

**安全性关键事实**：目录只在 onboarding / 画像修订时作为「种子推荐」被读取；用户确认后订阅落在 DB。目录数据缺失、损坏、写错，**只影响新推荐，不影响任何存量订阅与采集**。这是本设计敢用 fail-soft 策略的前提。

**Tavily 源形态**：查询词直接编码在 URL 中（`api.tavily.com/search?q=...`），无独立 query 字段，schema 与其他源完全一致；`query_disclosure` 提示文本为运行时生成，不进数据。

## 4. 总体架构与配置文件位置

**配置文件位置（唯一权威口径，回答「以后配置文件放哪里」）**：

| 层 | 路径 | 谁来改 | 生命周期 |
| :-- | :-- | :-- | :-- |
| 内置层 | 仓库内 `backend/mica/knowledge/catalog.d/*.toml` | 维护者 / 社区数据 PR | 随包分发、git 版本化、CI 强校验 |
| 用户层 | `<工作区根>/.data/catalog.d/*.toml`（工作区根 = `runtime.sqlite` 所在 `.data/` 目录的父目录，开发环境即仓库根） | 用户本人（或未来的设置页 UI，写文件） | 随 `.data/` 一起被备份体系覆盖；卸载重装不丢 |

```
backend/mica/knowledge/catalog.d/*.toml   ← 内置层：随包分发、git 版本化、CI 强校验
<工作区根>/.data/catalog.d/*.toml           ← 用户层：加领域/补源/覆盖/停用，被备份体系覆盖
                    │
                    ▼
        loader（catalog.py 重写）
        解析 → schema 校验 → 按 domain.id 跨文件合并 → mtime 缓存
                    │
                    ▼
   list_catalog_domains() / match_catalog_for_domains() / match_workspace_catalog()
                （对外 API 签名不变）
```

要点：

- **合并单位是「领域条目」，文件布局自由**。合并按 `domain.id` 跨所有文件进行；内置层按「每专业领域一文件 + general.toml」组织只为评审顺手，不是规则。跨领域学术增强（如 PubMed 同时服务医学与生物）可以是一个文件里的多个领域片段，各 append 各的领域——不会出现「学术包拆 9 个文件」的别扭。
- **用户层选文件而非 DB**：目录是可分享的策展数据（拷给朋友即用）；未来若有 UI，UI 写文件、文件仍是唯一真源，避免文件与 DB 双通道打架。
- 用户层文件建议原子写（临时文件 + rename），半写文件会在下一次 mtime 变化后自愈。

## 5. 数据 Schema（TOML）

### 5.1 领域（domain）

| 字段 | 类型 | 必填 | 说明 |
| :-- | :-- | :-- | :-- |
| `id` | string | ✅ | `^[a-z0-9_]+$`，全局合并键 |
| `name` | string | ✅ | 展示名 |
| `aliases` | [string] | ✅ | ≥1 项；匹配用的别名（NFKC+casefold 精确命中） |
| `keywords` | [string] | ➖ | 关注关键词（通用领域为空数组） |
| `exclude_keywords` | [string] | ➖ | 排除关键词 |
| `description` | string | ➖ | 一句话说明（通用领域有） |
| `group` | string | ➖ | `general` \| `specialist`（默认 `specialist`）；迁移期保留以保证快照一致，`group_label` 由 loader 按 group 派生注入，不落数据 |
| `parent` | string | ➖ | 学科大类 id（如 `cs_ai`）。**目标划分（附录 D.4）落地后取代 general/specialist 二分组**作为展示分组；大类本身不参与别名匹配，匹配算法不变 |
| `enabled` | bool | ➖ | 默认 `true`；`false` 时整个领域（含其源）不进推荐 |

### 5.2 源（domain.sources[]）

| 字段 | 类型 | 必填 | 说明 |
| :-- | :-- | :-- | :-- |
| `id` | string | ✅ | `^[a-z0-9_]+$`，领域内唯一；**新增字段**，覆盖/停用的引用键 |
| `title` | string | ✅ | 展示名 |
| `url` | string | ✅ | `http(s)://`；Tavily 查询词编码在 URL 内 |
| `adapter` | string | ✅ | 必须在 `sources.py` 的 `ADAPTERS` 注册表内（loader import 该常量，不维护第二份名单） |
| `interval_hours` | int | ✅ | 1–720，越界拒绝（策展数据就该是对的，不做静默钳制） |
| `reason` | string | ✅ | 推荐理由（onboarding 展示） |
| `keywords` | [string] | ➖ | 源级筛选关键词 |
| `kind` | string | ➖ | **新增字段**，内容形态，枚举：`topic`（课题级检索）/ `journal_toc`（期刊目录）/ `preprint`（预印本）/ `proceedings`（会议论文集）/ `working_paper`（工作论文）/ `standard`（标准与规范，如 RFC、OCP Spec）/ `release`（官方发布说明）/ `news`（行业媒体）/ `blog`（研究或工程博客）/ `search`（定向搜索） |
| `tier` | string | ✅ | **新增字段**，权威层级，枚举：`primary`（一手研究）/ `authority`（圈内必读的权威二手）/ `official`（官方工程信号）/ `vendor`（厂商或机构宣传）/ `search`。专业性门禁（§10）的计数依据——`kind` 只说明形态，`tier` 才回答「内行认不认」 |
| `key_provider` | string | ➖ | **密钥引用**：需要 API Key 的源只声明 provider 名（`tavily`/`brave`/`searxng`，与 `search_providers.OPTIONS` 同步，测试校验）。**密钥值永不进入目录数据**——实际读取走 `SettingsStore.search_key_configured(provider)`（密钥库 `search_<provider>_api_key` + 环境变量 + Tavily Key 池），目录 API 输出只带 `key_configured: bool`，不回显密钥 |
| `enabled` | bool | ➖ | 默认 `true` |

### 5.3 示例

```toml
# catalog.d/clinical_medicine.toml —— 内置层：每专业领域一文件
[domain]
id = "clinical_medicine"
name = "临床医学"
aliases = ["医疗", "医学", "healthcare"]
keywords = ["医学", "临床", "医药", "循证"]
exclude_keywords = ["股价涨跌", "促销活动"]

[[domain.sources]]
id = "arxiv-clinical"
title = "arXiv 临床与医疗信息学论文流"
url = "https://export.arxiv.org/api/query?..."
adapter = "academic_arxiv"
interval_hours = 24
kind = "topic"
reason = "跟踪临床 AI 与医疗信息学最新论文"

[[domain.sources]]
id = "nejm"
title = "NEJM 最新目录"
url = "https://www.nejm.org/action/showFeed?jc=nejm&tipo=etoc&feed=rss&feed=atom"
adapter = "rss"
interval_hours = 24
kind = "journal_toc"
reason = "医学四大刊之首，目录级追踪"
```

```toml
# .data/catalog.d/my-overlay.toml —— 用户层：三种典型用法
# ① 给内置领域补源（跨文件按 domain.id 合并）
[[domain.sources]]
domain_id = "computer_science"          # 省略 [domain] 头即为「仅追加源」模式
id = "acm-pacmnet"
title = "ACM PACM 系列 TOC"
url = "https://dl.acm.org/action/showFeed?jc=pacmnet"
adapter = "rss"
interval_hours = 48
kind = "journal_toc"
reason = "PACM 开放获取"

# ② 覆盖内置源（同 domain 内同 source.id，整体替换）
# ③ 停用（enabled = false，领域级或源级）
```

> 注：① 的「仅追加源」片段语法（`domain_id` + 无 `[domain]` 头）在实施时如发现 TOML 表达别扭，可改为显式 `[domain]\nid = "computer_science"\n# 其余字段省略 = 不覆盖`，以实施时可读性定夺，不改变合并语义。

### 5.4 候选输出字段的兼容约定

`match_catalog_for_domains` 的候选沿用既有 `kind`（`topic_search`/`publisher_feed`，前端契约不变）；目录源的内容形态与层级经 **`source_kind` / `tier` / `key_configured` 三个 additive 字段**透出，前端按需消费。

## 6. 合并语义（精确规则）

模糊的合并规则是配置系统的头号烂源，以下逐条钉死：

| 操作 | 规则 |
| :-- | :-- |
| 新领域 | 任一层可建；**同层**出现重复 `domain.id` → 记错误日志、跳过后者 |
| 补源 | 跨层、跨文件按 `source.id` 求并集（同一 `domain.id` 下） |
| 覆盖领域字段 | 用户层**按字段**替换（只替换其文件中出现的字段；`name`/`aliases`/`keywords`/`exclude_keywords`/`description`），未出现的字段保留内置值 |
| 覆盖单个源 | 用户层出现与内置层相同的 `source.id` → **整体替换**该源（显式、可预测，不做源级字段 merge） |
| 停用 | `enabled = false`：领域级（整个领域含源不进推荐）或源级 |
| 多用户文件触碰同一领域 | 文件按文件名排序加载，后加载者胜 |
| `group_label` | 不落数据，loader 按 `group` 派生注入，保证输出 shape 与今天一致 |

合并只在「领域条目」粒度发生；`kind`/`id` 等新增字段随条目透传，前端按需消费（additive，不破坏 D.2 已文档化的字段契约）。

## 7. 校验规则与失败策略

**加载期校验清单**（逐文件执行，报错含文件名+行号，`tomllib` 原生支持）：

1. TOML 语法可解析；
2. domain：必填字段齐全、`id` 匹配 `^[a-z0-9_]+$`、`aliases` ≥1 项、`group` ∈ 枚举；
3. source：必填字段齐全、`id` 匹配规范且领域内唯一、`url` scheme ∈ {http, https}（拒绝 `file://` 等意外抓取目标）、`adapter` ∈ `ADAPTERS`、`interval_hours` ∈ [1, 720]、`kind` ∈ 枚举；
4. 同层 `domain.id` 重复 → 该文件整体跳过（见失败策略）。

**失败策略分层**：

| 层 | 坏文件时行为 | 理由 |
| :-- | :-- | :-- |
| 用户层（`.data/catalog.d/`） | 记 WARNING（文件名+行号+原因），跳过该文件，内置目录照常服务 | 个人工具的容错底线：用户改坏配置不应影响服务；半写文件在下一次 mtime 变化后自动重读 |
| 内置层（包内 `catalog.d/`） | 运行时同样跳过 + ERROR 日志（应用照常启动，因目录非关键路径）；**但 CI 测试 fail-loud** | 带病内置文件是发布事故，应在合入前拦住，而不是靠运行时兜底 |

## 8. 加载与缓存

- loader 以 `(path, mtime)` 集合为缓存 key；目录文件集合或任一 mtime 变化即重载。`list_catalog_domains()` 为 onboarding 请求期调用，请求频率低，重载成本可忽略。
- 效果：用户把 TOML 丢进 `.data/catalog.d/`，刷新 onboarding 页即见，**免重启**。
- 不引入后台 watch 线程（无必要复杂度），惰性 mtime 检查即可。
- 常规日志（python logging）记录加载/跳过事件即可，不进 runlog 结构化打点体系（那属于任务 stage）。

## 9. 兼容性

1. **对外 API 不变**：`list_catalog_domains` / `match_catalog_for_domains` / `match_workspace_catalog` / `MAX_SOURCE_CANDIDATES` 签名与行为保持；
2. **模块变量兼容导出**：`DOMAIN_CATALOG` / `GENERAL_CATALOG` 保留为 loader 合并产物的模块级属性（当前模块外零直接引用，纯保险）；
3. **输出 shape 不变**：`group_label` 由 loader 注入、新增字段（`id`/`kind`/`enabled`）透传为 additive 字段；
4. **打包**：`pip install -e` 开发模式直接可见；`pyproject.toml` 增加 `[tool.setuptools.package-data]` `mica = ["knowledge/catalog.d/*.toml"]`，防将来非 editable 安装丢文件；`build.sh` 整目录拷贝 backend，win32 包自动跟随；
5. **新依赖**：零（`tomllib` 为 Python 3.12 标准库，符合现有最低版本要求；win32 embed 含标准库，已确认可行）。

## 10. 测试策略

| 测试 | 内容 | 阶段 |
| :-- | :-- | :-- |
| 快照平移 | 迁移前冻结 `list_catalog_domains()` 输出为 JSON 快照；迁移后断言 loader 输出 ≡ 快照（忽略新增 `id`/`kind`/`enabled` 字段） | 第 1 步的验收门 |
| 合并语义 | 上表每条规则一个用例：跨层补源、按字段覆盖、同 id 整体替换、领域/源级停用、同层重复 id 跳过、多文件顺序 | 第 2 步 |
| fail-soft | 用户层坏文件（语法错/缺字段/坏 adapter/坏 URL scheme）→ 跳过 + 内置目录照常 | 第 2 步 |
| 内置层门禁 | 包内全部 `catalog.d/*.toml` 通过校验器（fail-loud） | 第 1 步起常驻 |
| **专业性门禁** | 每个专业领域（附录 D.1 三个问题的机器版）：① ≥1 条 `kind = "topic"`（课题级骨干）；② ≥2 条 `tier = "primary"` 且 `kind ∈ {journal_toc, preprint, proceedings, working_paper}`（一手研究场所）；③ ≥1 条 `tier = "authority"`（圈内必读）；④ 去掉 `vendor`/`search` 后不得为空。通用关注领域放宽为 ①＋≥1 条 `tier ∈ {primary, authority}` | 第 4 步逐领域从红转绿，之后常驻 |

专业性门禁取代了早期只按 `kind` 计数的方案：只看形态会把厂商博客标成 `news` 蒙混过关，加上 `tier` 后「新闻稿冒充研究」会在 CI 直接变红。按此门禁，现有 8 个专业领域**全部不达标**：7 个连「一手研究场所」这一关都过不了，唯一过关的临床医学也缺课题级骨干与圈内必读（附录 D.2）——这是预期中的起点，不是回归。

## 11. 实施计划（风险递增排列）

| 步骤 | 内容 | 验收 | 状态 |
| :-- | :-- | :-- | :-- |
| **1. 抽取 + 平移** | 重写 `catalog.py` 为 loader + 校验器 + mtime 缓存（快照平移因目录整体重划被 D.4 路线吸收） | 全部现有测试绿 | ✅ 2026-12-03 |
| **2. 用户层** | `catalog.d/` 双层加载与合并（含稀疏追加片段）；合并语义/fail-soft/密钥/别名唯一测试；pyproject package-data | 用户文件加源/覆盖/停用均生效且免重启 | ✅ 2026-12-03 |
| **3. 首批数据落地** | 按 D.4 目标划分直接落地 24 领域 / 69 源（未走旧字面量过渡），全部经三轮探针实测并标注 `tier`/`kind`；Tavily 新闻搜索源按密度规则删除 | 补源全程未改一行采集代码 | ✅ 2026-12-03 |
| **4. 深化（v2）** | 附录 A 待补清单：openalex/proceedings 适配器、CF 拦截名单的采集通道、薄领域加深；门禁缺口集收窄 | 专业性门禁全绿 | ⬜ 路线图 |

第 3 步与第 1、2 步的关系是设计意图的自证：**新源进来是数据 PR，不是代码 PR**。但配置化本身不产生专业性——专业性来自附录 D.1 的准入门槛和逐领域策展。

## 12. 风险与对策

| 风险 | 对策 |
| :-- | :-- |
| TOML 表达力不足/片段语法别扭 | 数据结构本就是平铺 dict 列表，无逻辑；实施时若「仅追加源」片段别扭可改为省略字段式（§5.3 注），语义不变 |
| 用户改坏配置产生支持负担 | fail-soft + 带行号的 WARNING 日志；目录非关键路径，最坏只是看不到某条推荐 |
| 数据文件在非 editable 安装下丢失 | pyproject package-data 声明（第 2 步内完成） |
| 附录 A 清单与数据漂移 | 后续可加 30 行 dump 脚本从数据文件生成本文档附录 A 表格（可选，见 §13） |
| 目录 URL 失效 | 非新增风险：采集层已有 per-source 失败退避（`source_backoff_*`），配置化不改变该行为 |
| git blame 历史断裂 | 一次性 `git log --follow` 可追；换取此后所有数据变更为干净 diff |

## 13. 后续可选演进（本设计不含）

- `scripts/dump_catalog.py`：从 `catalog.d/` 生成本文档附录 A 表格，文档永不漂移；
- 设置页「目录管理」入口：UI 读写 `.data/catalog.d/` 文件（文件仍为唯一真源）；
- 「领域包」分发：社区以单文件 PR 贡献领域增强，合并机制天然支持（§4）。

---

## 附录 A：内置目录清单——8 大类 / 24 领域 / 69 源（v1 基线，2026-12-03 上线）

> 旧 16 领域 / 39 源基线（含 Tavily 定向搜索）已被本基线整体替换；旧清单与审计见附录 D。
> 收录原则：① 2026-12-03 三轮探针实测可达（HTTP 200 + feed 结构 + 条目≥3 + 新鲜度）；② 新闻密度规则——纯新闻站不入专业领域；③ 逐源标注 `tier`/`kind`。数据文件 `backend/mica/knowledge/catalog.d/*.toml`（8 个分类文件）为唯一权威，本附录只做概览。

### 大类与领域（每领域：课题骨干 / 一手场所 / 权威必读）

| 大类 | 领域 | 源数 | 构成 |
| --- | --- | --- | --- |
| 计算机与人工智能 `cs_ai` | 机器学习研究 `ml_research` | 6 | arXiv cs.LG/stat.ML、DeepMind、OpenAI、Alignment Forum、Quanta |
| | 大模型与推理系统 `llm_systems` | 4 | arXiv cs.CL/AI、HF 博客、vLLM Releases、Interconnects |
| | 系统与云原生 `systems_cloud` | 7 | arXiv cs.DC、LWN、HN、K8s 博客、Rust Releases、Meta/AWS 工程博客 |
| | 网络与互连 `network_interconnect` | 5 | arXiv 交换互连检索（类目+关键词，替代旧精确短语）、IETF、OCP、Next Platform、Cisco(vendor) |
| | 信息安全 `security` | 5 | arXiv cs.CR、Krebs、Schneier、CISA、Project Zero |
| 电子与硬件 `hardware` | 芯片与先进封装 `chips_packaging` | 4 | arXiv cs.AR、Nature Electronics、SemiEngineering、STH(vendor) |
| 自然科学与数学 `natural` | 物理与天文 `physics_astronomy` | 2 | arXiv astro-ph、Nature Physics |
| | 数学 `mathematics` | 1 | arXiv math.AG（顶刊目录待补） |
| | 化学与材料 `chem_materials` | 2 | arXiv physics.chem-ph、cond-mat.mtrl-sci |
| | 地球与环境科学 `earth_environment` | 2 | arXiv physics.ao-ph、Nature Climate Change |
| | 量子计算 `quant_computing` | 2 | arXiv quant-ph、Quantum 期刊 |
| 生命科学与健康 `life` | 临床医学 `clinical_medicine` | 4 | NEJM、Lancet、JAMA、Nature Medicine（全 journal_toc/primary） |
| | 生命科学与生物医药 `bio_life` | 3 | Nature、Science、Nature Biotechnology |
| | 神经与认知科学 `neuro_cognitive` | 2 | arXiv q-bio.NC、Nature Neuroscience |
| 工程与制造 `engineering` | 机器人与具身智能 `robotics_embodied` | 2 | arXiv cs.RO、IEEE Spectrum 机器人 |
| | 新能源与储能 `energy_storage` | 2 | arXiv physics.app-ph、Nature Energy |
| 经济、金融与管理 `econ` | 经济学与宏观研究 `econ_macro` | 3 | arXiv econ.GN、Fed 新闻稿(official)、BIS 新闻稿(official，标题已如实) |
| | 投资研究与量化金融 `investing_quant` | 1 | arXiv q-fin |
| 法律、政策与社会 `law` | 法律与监管 `law_regulation` | 1 | Federal Register 官方法规 RSS（`/documents/rss` 实测 200 条目） |
| | 科技政策与 AI 治理 `tech_policy_ai` | 2 | EFF、NIST 博客 |
| 人文、设计与公共议题 `humanities` | 产品与设计 `product_design` | 3 | arXiv cs.HC、NN/g、Smashing |
| | 人文与社会 `humanities_society` | 1 | Aeon |
| | 文化与公共事务 `culture_public` | 2 | 联合国新闻中文、The Conversation |
| | 农业与食品 `agriculture_food` | 3 | FAO、Nature Food、AgFunderNews |

**未知领域兜底（P1 已实施）**：匹配失败时首选「arXiv 全文检索（勾选，`tier=primary`）」，Google 新闻降为不勾选补充——研究者输入任意课题不再只得到新闻。

### 排除清单（v1 刻意不收，防止「内行看笑话」）

- **Cloudflare/反爬拦截（探针两轮 403/429，生产采集同样会被 cf-mitigated 跳过）**：biorxiv、medRxiv、PubMed 保存检索 RSS、Carbon Brief、EOS、EE Times、MIT SMR、Sloan、ACM Queue、APS（PRL/Physics）、Cell 系（Cell/Joule）、eLife（406）、PV Magazine、IEA、CleanTechnica、The Robot Report、SpaceNews、The Record、Lawfare、VoxEU、IMF、SemiAnalysis、IAPP、Eur-Lex（202）、Chemistry World（202）。
- **新闻密度规则删除**：8 条 Tavily `topic=news` 定向搜索（全部）、designboom、MIT News、EdSurge、联合国新闻英文版（中文版保留）、NOAA、HBR、Brookings、AQR、OECD AI、Stanford HAI、IETF 之外的机构新闻页。
- **旧目录名实不符已修**：BIS「研究公告」→ 如实改「官方新闻稿」；ServeTheHome/Cisco → `tier=vendor`；legal_policy 去掉「法律/知识产权」别名（名实分离）。

### 待补（v2 路线，按 D.5）

- **需新适配器**：OpenAlex（作者/机构级追踪）、proceedings（NeurIPS/ICML/USENIX 论文集列表页）、ACM/IEEE 官方 API（需机构 Key）。
- **需代理池/浏览器 UA 采集**（现有 `web` 适配器改造）：biorxiv/medRxiv/PubMed、APS、Cell 系、VoxEU 等 CF 拦截名单。
- **待人工核对正确 feed 路径**：NBER、FEDS Notes、BIS 工作论文、HBR、BMJ、C&EN、Nature Chemistry（`.rss` 404×3）、EdArXiv。
- **薄领域加深**：mathematics、investing_quant、law_regulation、humanities_society、earth_environment、energy_storage（各 1–2 源，靠上述适配器解锁）。

## 附录 B：学术/专业研究源缺口清单与计数口径（2026-12-03 复盘，迁自 spec D.4）

> **时效注**：本附录 ✅ 标记基于当日 curl 抽测；其后三轮全量探针（150+ URL，含条目数与新鲜度）发现其中 biorxiv / medRxiv / PubMed / EUR-Lex 等对程序化访问返回 403/429/202（Cloudflare 级拦截），已被附录 A 排除清单收编，以附录 A 为准。

**计数口径修正**：39 个内置源应分层计数，不宜混称「覆盖广」：

| 层 | 现状 | 计数 |
| --- | --- | --- |
| 学术论文/期刊目录（可直接给研究者的） | arXiv×3（cs.AR/NI、cs.CL/AI、cs.RO）+ NEJM/Nature Medicine/Lancet 期刊目录 | **4 站点 6 条** |
| 行业媒体与官方机构 RSS | Next Platform、Cisco、HuggingFace、EE Times、STH、Fed、BIS、NIST、EFF、K8s、IEEE Spectrum、联合国系列等 | 23 条 |
| Tavily 定向搜索（需 Key，默认不选） | 每个专业领域 1 条 | 8 条 |
| GitHub Releases | vLLM、Rust | 2 条 |

**结构性缺口**（比单个站点缺失更重要）：
1. **课题/作者/会议级追踪入口缺失**：当前目录只到「领域」粒度；研究者真正的需求是「跟踪某课题/某作者/某会议」。PubMed 保存检索 RSS 已实测可用（`https://pubmed.ncbi.nlm.nih.gov/rss/search/<课题词>/limit/20/`，HTTP 200），**现有 `rss` 适配器即可直接吃**，应做成初始化与运行时的标准入口。
2. PubMed 目前只在「定向深挖」按需使用，未列入持续订阅。

**各专业领域缺失的研究站点清单**（✅=已实测可达；⚠️=模式正确但需适配器/Key/人工复核）：

| 领域 | 缺失的研究站点 | 内容形态 | 接入路径 |
| --- | --- | --- | --- |
| 计算机通用 | **PubMed 保存检索 RSS**（课题级）、**ACM DL TOC RSS**（✅ `dl.acm.org/action/showFeed?jc=<title>`）、DBLP API（✅ 202）、OpenAlex API（✅ 免费无 Key）、Semantic Scholar API（⚠️ 匿名 429，需 Key）、IEEE Xplore TOC RSS（⚠️ 反爬 418，需浏览器 UA/官方 API） | 期刊/会议目录、课题检索 | rss / 新增 openalex、dblp、s2 适配器 |
| 交换芯片与算力网络 | IEEE 通信/架构汇刊 TOC（同 IEEE 限制）、ACM SIGCOMM/PACMNET、USENIX NSDI/ATC 论文集（无 RSS，需 listing 适配器）、arXiv cs.DC/cs.PF 补充分类（✅） | 会议论文集、期刊目录 | rss / 新增 proceedings 适配器 |
| AI 工程 | **OpenAlex/HF Daily Papers**、ML 会议（NeurIPS/ICML/MLSys）论文集、Microsoft/Google Research 博客 RSS、Papers with Code 已并 HF（废弃） | 论文集、研究博客 | rss / proceedings 适配器 |
| 芯片半导体 | Nature Electronics / Nature 系刊 RSS（⚠️ `nature.com/<j>.rss` 模式正确，单刊 404 待人工核对）、IEEE VLSI/IEDM、SemiAnalysis（Substack RSS）、ISSCC | 期刊目录、行业研究 | rss |
| 临床医学 | **medRxiv RSS（✅）**、**bioRxiv latest XML（✅）**、JAMA RSS（✅）、BMJ、Cell、ClinicalTrials.gov API v2（新药试验登记）、FDA 新药批准 RSS、NICE 指南更新、Cochrane | 预印本、期刊目录、试验登记 | rss / 新增 clinictrials 适配器 |
| 金融宏观 | SSRN eJournal RSS（⚠️ 待核对）、NBER 工作论文（⚠️ feed 404 待查正确路径）、IMF/世界银行研究 RSS、Fed 地区银行研究（Dallas/Minneapolis）、VoxEU/CEPR、FRED 数据发布 | 工作论文、机构研究 | rss |
| 法律政策 | **Federal Register RSS（✅）**、**EUR-Lex 立法 RSS（✅ 202）**、SSRN 法学 eJournal、IAPP 隐私新闻、各国 AI 法案追踪（OECD AI Policy Observatory） | 法规原文、政策动态 | rss |
| 基础软件云原生 | ACM SIGOPS/SIGMOD、VLDB（开放论文集）、USENIX OSDI/ATC、AWS/Google/Azure/Meta 工程博客 RSS | 会议论文集、工业研究博客 | rss / proceedings 适配器 |
| 新能源与具身智能 | Science Robotics etoc（⚠️ 404 待核对）、IEEE T-RO TOC（同 IEEE）、Nature Energy（⚠️ 同 Nature 系）、Joule（Cell 系 RSS）、PV Magazine、arXiv cs.SY | 期刊目录 | rss |

**新增适配器建议（优先级）**：
1. `pubmed_rss`（或直接用现有 `rss`）：课题级订阅的标准入口，UI 上在「订阅来源」给「按课题跟踪文献」模板。
2. `openalex`（免费 REST）：按课题/作者/机构聚合追踪，弥补「作者级」缺口。
3. `proceedings`（USENIX/NeurIPS 等开放论文集列表页解析）。
4. IEEE/ACM 官方 API（需机构 Key，放最后）。

**验收口径**：每接入一个学术源，附录 A/B 同步更新「学术目录层」计数。早期口径为「每专业领域至少 1 条课题级可检索源 + 2 条期刊/会议目录」；该口径只看数量不看权威层级，已由附录 D.1 的专业性门禁（§10）取代。

## 附录 C：增补一个行业/知识源的操作要点（配置化后流程，承自 spec D.5）

**内置层（维护者 / 社区 PR）**：

1. 新建或编辑 `backend/mica/knowledge/catalog.d/<领域>.toml`：新领域写完整 `[domain]` 头 + `[[domain.sources]]`；给已有领域补源则在任一文件中声明同 `domain.id` 并追加源条目（跨文件按 `domain.id` 合并，见 §6）。
2. 源必填字段：`id / title / url / adapter / interval_hours / reason`；学术源建议补 `kind`（`topic` / `journal_toc` / `proceedings`），供 §10 计数门禁统计；`tavily_search` 源默认不勾选，须在 reason 中声明需要 Key。
3. 领域匹配是全等匹配（NFKC + casefold，见 spec D.2）：新领域务必在 `aliases` 里补齐用户可能输入的口语说法。
4. 若该领域候选源总数较多，注意 30 条候选池上限（`MAX_SOURCE_CANDIDATES`）与采集 `max_sources` 容量——超出部分会被截断并回报计数。
5. 提交前跑 `backend/tests`：内置层文件校验 fail-loud；如快照平移测试因目录合法扩充而红，按流程更新快照。

**用户层（无需改代码、免重启）**：

- 把 TOML 文件放进 `<工作区根>/.data/catalog.d/` 即生效：加源、覆盖（同 `source.id` 整体替换，如换镜像 URL/调 interval）、停用（`enabled = false`），语义见 §6。
- 坏文件会被跳过并在日志中给出文件名+行号（§7），不影响其余目录。

**过渡期说明**：配置化已于 2026-12-03 完成（§11 第 1–3 步），内置层与用户层均走 `catalog.d/*.toml` 数据文件；`catalog.py` 中不再有目录字面量。

---

## 附录 D：领域划分与专业性审计（2026-12-03，内行视角）

> **结论**：现有 16 领域 / 39 源不能作为对外宣称的「专业目录」基线。划分存在粒度失衡与三处硬拼；源的专业性两极分化——临床三刊、The Next Platform、Carbon Brief、arXiv cs.RO 是内行认可的选法，但 8 个专业领域里 4 个没有一个一手研究源，另 3 个只有 1 条且都是 arXiv，2 个领域的名字与源完全对不上。配置化（本设计 §4–§8）是修复的前提——重划变成数据变更——但配置化本身不产生专业性，专业性来自 D.1 的准入门槛加逐领域策展。
>
> 附录 B 的缺口审计只回答了「现有领域内缺哪些站」，没有质疑领域清单本身，这是本附录补上的部分。

### D.1 审计标准：内行会问的三个问题

1. 这个领域公认的 Top 3 发表场所在不在？——对应**一手研究源**（`tier = primary`）。
2. 圈内人每天/每周必读的那一两个媒体或博客在不在？——对应**权威二手源**（`tier = authority`，如 LWN、SemiAnalysis、Carbon Brief）。
3. 有没有把新闻稿、评测站、厂商博客当成研究源？——**以次充好**，是「被内行看笑话」的主要来源。

机器可检验版本即 §10 的专业性门禁（课题级骨干 ≥1、一手研究场所 ≥2、圈内必读 ≥1、去掉厂商与搜索后不得为空）。领域粒度标准：**能数出 Top 3 场所的最小单位**（一个会议簇 / 一个科室）；数不出来说明太宽或硬拼。

### D.2 逐领域审计

门禁四列依次对应 D.1 的机器版：① 课题级骨干 ≥1；② 一手研究场所 ≥2；③ 圈内必读 ≥1；④ 去掉 vendor/search 后非空。判定依据为 `catalog.py` 中各源的实际 URL（非标题）。

**专业领域（8 领域 / 28 源）**

| 领域 | 现有源（按实际形态） | 一手研究源数 | 内行视角 | ① ② ③ ④ |
| --- | --- | --- | --- | --- |
| 交换芯片与算力网络 | arXiv 精确短语查询、OCP 邮件列表、The Next Platform、Cisco 厂商博客 | 1 | 全目录策展最深的一个，Next Platform 与 OCP 选得对。但 arXiv 查询是 `all:"switch architecture"` 精确短语——数据中心网络论文多写 switching / fabric / load balancing / routing，会大面积漏检；缺 IETF（RFC 才是网络界的一手标准）、SIGCOMM/NSDI、UEC/OCP 规范文档、芯片厂商网络官方。**粒度过细：一个子专业与「临床医学」整个门类同级** | ✓ ✗ ✓ ✓ |
| AI工程与大模型系统 | Hugging Face 博客、arXiv `cs.CL OR cs.AI`、vLLM 发布说明 | 1 | 源更像「LLM 应用工程」；**arXiv 查询漏了 cs.LG**（机器学习最大的类目），别名却挂着「人工智能」「机器学习系统」——做 CV / RL / 理论的人选了它拿到的是 NLP 加工程内容。缺 HF Daily Papers、顶会论文集（NeurIPS / ICML / ICLR）、各家研究博客。另：查询未加括号的 `cat:A OR cat:B` 写法需验证 arXiv API 的运算优先级是否如预期 | ✓ ✗ ✗ ✓ |
| 芯片半导体与先进封装 | EE Times、ServeTheHome | **0** | ServeTheHome 是服务器整机评测站，不是半导体研究源；EE Times 偏产业新闻。缺 IEEE（ISSCC / IEDM / VLSI / JSSC）、Nature Electronics、SemiAnalysis、Semiconductor Engineering、代工厂官方。**全目录最弱：零一手源** | ✗ ✗ ✓ ✓ |
| 临床医学与生命科学 | NEJM、Nature Medicine、The Lancet | 3 | 三刊选得专业，是全目录最硬的一组。但「生命科学」部分零源——基础生物学读的是 Nature / Science / Cell / bioRxiv / eLife，不是临床刊；缺 JAMA / BMJ、PubMed 课题级、ClinicalTrials.gov、临床指南。**名不副实（生命科学 = 0）** | ✗ ✓ ✗ ✓ |
| 金融研究与宏观投资 | Fed 全部新闻稿（`feeds/press_all.xml`）、BIS 全部新闻稿（`doclist/all_pressrels.rss`） | **0** | BIS 条目标题写「研究公告」、理由写「研究报告」，URL 实为全部新闻稿列表；Fed 同为 press releases。宏观研究者读的是 FEDS Notes / 工作论文、地区联储研究、NBER、CEPR/VoxEU、SSRN。「投资 / 量化 / 资产配置」零源。**以次充好：新闻稿 ≠ 研究** | ✗ ✗ ✗ ✓ |
| 法律合规与技术政策 | NIST 网络安全博客、EFF 更新 | 0 | 两条源本质是网络安全与数字权利，只属科技政策的一小角；别名却挂着「法律」「合规」「知识产权」——商事律师选了它拿到的是 EFF。缺 Federal Register、EUR-Lex、判例来源、IAPP、SSRN 法学。**名宽实窄** | ✗ ✗ ✓ ✓ |
| 基础软件与云原生系统 | Kubernetes 官方博客、Rust 发布说明 | **0** | 两条都是官方发布说明，像「云原生运维」而非系统研究；别名挂着「操作系统」「内核」「数据库」。缺 LWN（内核圈公认必读）、ACM Queue、SOSP / OSDI / SIGMOD / VLDB、arXiv cs.OS / cs.DC、一线工程博客。**零一手源且缺圈内必读** | ✗ ✗ ✗ ✓ |
| 新能源与具身智能制造 | arXiv cs.RO、IEEE Spectrum 机器人频道 | 1 | 储能电池、机器人具身、自动驾驶、智能制造是四个社区、四套顶刊顶会，被硬拼成一个；**现有两条源全是机器人，「新能源」零源**——做固态电池的人选了它拿到的是 cs.RO。机器人半边缺 CoRL / RSS / ICRA 论文集。**名不副实最严重** | ✓ ✗ ✓ ✓（仅机器人半边） |

**通用关注领域（8 领域 / 11 源，平均 1.4 源/域）**

| 领域 | 现有源 | 内行视角 |
| --- | --- | --- |
| 环境与气候 | Carbon Brief | 选得好——气候圈公认的权威解释性媒体。但作为一门硬学科，IPCC / AGU / Nature Climate Change 等研究源为零 |
| 产品与设计 | Nielsen Norman Group、designboom | NN/g 选得好；designboom 是建筑与视觉设计，与 UX / 产品不搭。缺 TOCHI / cs.HC |
| 组织、经营与工作 | MIT Sloan Management Review | 尚可，但单源；缺学术侧（ASQ / Organization Science / SSRN） |
| 教育与学习 | MIT News 教育频道、EdSurge | 均为新闻；无教育研究源（EdArXiv、AERA 期刊） |
| 人文与社会 | Aeon | 思想随笔，非研究；描述含「心理」却无心理学源 |
| 文化与传播 | The Conversation | 跨学科解释性写作，非本学科源（附录 A 已自注「并非仅含文化内容」） |
| 公共事务 | 联合国新闻（中 / 英） | 机构新闻稿 |
| 农业与食品 | FAO 新闻室 | 机构新闻稿 |

通用组的「广度」只是名义上的：8 个领域里 6 个只有新闻稿或单源。**「通用 / 专业」二分实际等于「创始人领域 / 其他」**——气候科学是硬学科，却只有 1 条源躺在通用组。

### D.3 结构性问题（比单个源更根本）

1. **粒度失衡**：交换芯片（一个子专业）与临床医学（整个门类）同级。
2. **硬拼**：新能源 × 具身智能 × 智能制造、临床医学 × 生命科学、法律 × 技术政策——各自是不同社区、不同场所，名字并列掩盖了源的单一。
3. **创始人视角偏置**：专业组 8 个里 3 个（交换芯片、AI 工程、半导体）是数据中心 / AI 基础设施产业簇，且切得远比别的领域细。对「工程师、研究者」受众，缺的是整个自然科学、大半社会科学与多数工科。
4. **整片学科盲区**：数学、物理与天文、化学与材料、生物基础研究、地球科学、心理 / 认知 / 神经科学、经济学（作为学科）、统计 / 数据科学、信息安全（被错放进法律政策）、量子计算、嵌入式 / FPGA / EDA、软件工程 / 编程语言、机械 / 航空 / 化工等传统工科。
5. **别名放大错配**：匹配是别名全等（spec D.2），「人工智能」「法律」「金融」「操作系统」「新能源」这些口语词会把用户直接导向上表里不匹配的源。
6. **中文源缺位**：中文优先的产品只有联合国新闻中文一条中文源。机器之心、半导体行业观察、InfoQ 中文、FreeBuf 等国内内行必读均不在目录——它们多依托微信公众号、无公开 RSS，需要 `web` 适配器或 RSSHub。**这是适配器层缺口，配置化解决不了。**
7. **未知领域兜底只有 Google 新闻**：研究者输入「凝聚态物理」得到的是科普新闻。应升级为学术骨干源模板（arXiv 类目 / PubMed / OpenAlex / SSRN），再以 Google 新闻作补充。

### D.4 目标划分（建议稿 v0，待拍板）

**原则**：领域粒度对齐到「一个会议簇 / 一个科室」；展示分组由「通用 / 专业」二分改为 8 个学科大类（`parent` 字段，仅用于展示，不改匹配算法）；每个专业领域 = 1 条课题级骨干 + 2–3 条一手研究场所 + 1–2 条圈内必读 + 0–1 条官方或厂商信号；**达不到门禁的领域不上专业目录**（错误的源比没有源更伤专业形象）。广度由课题级骨干源兜底——arXiv 类目、PubMed、SSRN、OpenAlex 能给每个领域一条可信的一手入口，深度靠策展。

下表场所标注：`✓` 现有源保留；`✅` 附录 B 已实测可达；其余为该领域内行公认的场所，**feed 可达性待逐条实测，未经验证不得当作可用源**。

| 大类 | 领域 | 课题级骨干 | 一手研究场所（例） | 圈内必读（例） | 变化 |
| --- | --- | --- | --- | --- | --- |
| 计算机与人工智能 | 机器学习研究 | arXiv cs.LG | NeurIPS / ICML / ICLR 论文集、HF Daily Papers | OpenAI / DeepMind / Anthropic 研究博客、Alignment Forum | 新 |
| | 大模型与推理系统 | arXiv (cs.CL OR cs.DC) | 同左 | HF 博客✓、vLLM 博客与发布✓、Interconnects | 现 ai_engineering，收窄命名 |
| | 系统与云原生 | arXiv cs.OS / cs.DC | SOSP / OSDI / ATC、SIGMOD / VLDB | LWN、ACM Queue、一线工程博客、Hacker News | 现 systems_cloud，重做 |
| | 网络与互连 | arXiv cs.NI + cs.AR（关键词过滤） | SIGCOMM / NSDI、IETF RFC | The Next Platform✓、OCP✓；Cisco✓ 等厂商标 `vendor` | 现 switch_network 并入，作为重点词保留 |
| | 信息安全 | arXiv cs.CR | IEEE S&P / CCS / USENIX Security、CVE / NVD | Krebs on Security、Schneier、The Record、Project Zero；NIST CSRC（自 legal_policy 迁入） | 新 |
| | （可选）软件工程与编程语言 | arXiv cs.SE / cs.PL | ICSE / FSE / OOPSLA | Hacker News、Rust 发布✓ | 新 |
| | （可选）量子计算 | arXiv quant-ph | PRX Quantum 等 | 待策展 | 新 |
| 电子与硬件 | 芯片与先进封装 | arXiv cs.AR / cond-mat（关键词） | Nature Electronics、ISSCC / IEDM / VLSI（IEEE 限制，见附录 B） | SemiAnalysis、Semiconductor Engineering、EE Times✓；ServeTheHome✓ 移出或降为次要 | 现 semiconductor，重做 |
| | （可选）嵌入式与 FPGA | 待策展 | IEEE Micro | CNX Software、Hackster | 新 |
| 自然科学与数学 | 物理与天文 | arXiv physics.* / astro-ph | PRL / PRX、Nature Physics / Astronomy、AAS 期刊 | Quanta、APS Physics | 新 |
| | 数学 | arXiv math.* | Annals / Inventiones / JAMS 目录 | Quanta、AMS Notices | 新 |
| | 化学与材料 | arXiv cond-mat.mtrl-sci 等 | Nature Chemistry / Materials、Science | C&EN、ChemRxiv | 新 |
| | 地球与环境科学 | arXiv physics.ao-ph | AGU 期刊、Nature Climate Change / Geoscience、IPCC | Carbon Brief✓、EOS | 环境与气候自通用组升入 |
| 生命科学与健康 | 临床医学 | PubMed 课题级✅ | NEJM✓ / Lancet✓ / Nature Medicine✓、JAMA✅、BMJ、临床指南 | medRxiv✅ | 去掉「生命科学」 |
| | 生命科学与生物医药 | bioRxiv✅ | Nature / Science / Cell、eLife、Nature Biotechnology | GEN、Endpoints News | 新 |
| | （可选）神经与认知科学 | bioRxiv、PsyArXiv | Nature Neuroscience / Neuron | 待策展 | 新 |
| 工程与制造 | 机器人与具身智能 | arXiv cs.RO✓ | CoRL / RSS / ICRA、IEEE T-RO（IEEE 限制） | IEEE Spectrum 机器人✓、The Robot Report | 自 energy_robotics 拆出 |
| | 新能源与储能 | arXiv physics.app-ph（关键词） | Nature Energy、Joule、Nature Sustainability | IEEE Spectrum 能源、PV Magazine | 自 energy_robotics 拆出 |
| | （可选）航空航天与机械 | arXiv physics.flu-dyn | AIAA 期刊 | SpaceNews | 新 |
| 经济、金融与管理 | 经济学与宏观研究 | arXiv econ.GN | NBER、Fed 研究笔记与工作论文、BIS 研究工作论文、IMF | VoxEU / CEPR、Brookings | 现 finance_macro 的宏观半边，重做 |
| | 投资研究与量化 | arXiv q-fin.* | SSRN 金融、NBER 资产定价、JF / JFE / RFS 目录 | AQR Insights、CFA Institute | 现 finance_macro 的投资半边，新 |
| | 组织与经营管理 | SSRN 组织 | ASQ / Organization Science 目录 | MIT SMR✓、HBR | 自通用组升入 |
| 法律、政策与社会 | 法律与监管 | 待策展 | Federal Register✅、EUR-Lex✅、判例来源（CourtListener） | Lawfare、IAPP、SSRN 法学 | 重做 |
| | 科技政策与 AI 治理 | 待策展 | OECD AI Policy Observatory、NIST AI RMF | EFF✓、Stanford HAI | 现 legal_policy 改名收窄 |
| | （可选）教育研究 | EdArXiv | AERA 期刊、Review of Educational Research | EdSurge✓、MIT News 教育✓ | 现 education_learning，改为研究向 |
| 人文、设计与公共议题 | 产品与设计 | arXiv cs.HC | ACM TOCHI | NN/g✓、Smashing Magazine；designboom✓ 移出 | 调整 |
| | 人文与社会 | PsyArXiv | 待策展 | Aeon✓、LSE Review of Books | 调整 |
| | 文化与传播 / 公共事务 / 农业与食品 | 待策展 | Nature Food 等 | Project Syndicate、AgFunder News；联合国✓ / FAO✓ 标 `vendor` | 调整 |

合计：核心 24 领域 + 可选 6 领域。现有 16 领域的归宿：1 个合并（交换芯片并入网络与互连）、2 个拆分（金融、新能源具身）、2 个重做（半导体、基础软件）、3 个收窄或改名（AI 工程、临床医学、法律政策）、8 个调整后保留。

### D.5 分阶段修复

| 阶段 | 内容 | 验收 |
| --- | --- | --- |
| **P0 止损**（不依赖配置化，可先做） | 六处会被一眼看穿的问题：① `energy_robotics` 拆为「机器人与具身智能」「新能源与储能」，后者在补齐能源源之前不上线；② `clinical_medicine` 去掉「生命科学」或补 bioRxiv / Cell；③ `legal_policy` 改名「科技政策与数字权利」，去掉「法律」别名；④ arXiv AI 查询加 cs.LG 并加括号，switch 查询由精确短语改为类目 + 关键词过滤；⑤ Fed / BIS 换成研究 feed，或标题如实改写为「官方新闻稿」；⑥ ServeTheHome、Cisco 等按 `tier` 如实标注 | 逐条 URL 与标题一致，不再有名实不符 |
| **P1 骨干** | 每个领域一条课题级骨干源（arXiv 类目 / PubMed / SSRN / OpenAlex 模板，用户可改词）；未知领域兜底由「仅 Google 新闻」升级为「学术骨干源 + Google 新闻」 | 每个领域 ① 为 ✓ |
| **P2 重划** | `group` 二分换 `parent` 八大类；按 D.4 拆分硬拼、补盲区学科；逐领域策展到过门禁；复核别名 | 专业性门禁全绿 |
| **P3 扩展** | 可选领域；中文源（`web` 适配器 / RSSHub）；`openalex` / `proceedings` 适配器 | 按需求逐个领域过门禁 |

依赖关系：P0 与 P1 可在现 `catalog.py` 字面量上先做（小修），也可等配置化第 1–2 步完成后以数据变更形式做。**建议先完成配置化第 1–2 步（零行为变化），再以数据变更推进 P0–P2**——每次合并都被门禁检验。

---

## 附：决策记录（为什么不是别的方案）

1. **为什么不是 JSON**：无注释，人肉策展刚需注释。
2. **为什么不是 YAML**：引入 PyYAML 依赖 + 类型脚坑（挪威问题等）；TOML 有 stdlib 只读解析器（`tomllib`，3.12 起标准库）。
3. **为什么不留在 Python 里**：Python 字面量某种意义上也是配置，但用户层（非程序员编辑 .py）、社区数据 PR、doc 生成都做不到；且无加载期 schema 校验。
4. **为什么用户层不是 DB/API**：目录是可分享的策展数据；DB 通道与 UI 绑定，且与「拷贝文件即分发」冲突。Mica 已有 DB 覆盖通道（discovery_limits）用于数值调优，两类配置各归其位。
5. **为什么合并单位是领域而非文件**：D.4 的补源天然跨领域（PubMed 服务医学+生物、OpenAlex 服务 9 个领域），按文件合并会迫使学术包拆散。
6. **为什么源必须有 `id`**：现状源无身份是无法单独覆盖/停用的根因；也是专业性门禁按源计数的键。
7. **为什么 `kind` 之外还要 `tier`**：`kind` 只描述内容形态；厂商博客、机构新闻稿、评测站都可以是 `news`，只看形态无法识别「以次充好」。附录 D.2 中被标为「研究公告」实为新闻稿的源，正是靠 `tier` 才能在门禁里拦住。
8. **为什么划分用学科大类而不是通用/专业**：通用/专业二分把「策展深度」当成了「学科属性」，气候科学因此只剩 1 条源；学科大类与策展深度无关，只负责展示分组。
