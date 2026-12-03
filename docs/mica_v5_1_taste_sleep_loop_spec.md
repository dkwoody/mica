# Mica V5.1 — 认知画像（Living Taste Model）与每日睡梦（Sleep Review）学习闭环改造规格书

| 文档属性 | 内容 |
|---|---|
| 版本 | V5.1 Incremental Spec（基于当前 V5.0 代码基线增量演进） |
| 适用对象 | `agy` / `codex` 研发执行与评审 |
| 锚定基线 | `backend/mica/knowledge/{taste,sleep_review,usage,briefing,intelligence,reading_sources}.py`、`backend/mica/api/{briefing,reading_reports,knowledge,questions,sources,studio,workspace}.py`、`backend/mica/mcp_server.py`、`backend/mica/main.py`、`frontend/src/workspace/{TechnicalReading,GeminiReading,TasteModelDrawer,LibraryView,ItemDetailView,DiscoverySettings,WorkspaceShell,SignalCard,types}.tsx` |
| 核心原则 | 零破坏迁移、单机 SQLite 轻量闭环、P01 隐私红线物理守恒、全站统一三档价值标尺、变更全程有迹可寻、无 LLM 降级可用 |

## 1. 改造目标：从“单向半自动过滤器”升级为“日间快回响 + 夜间睡梦深巩固”双轨大脑

当前仓库中的「AI 对我的认知画像」已完成基础骨架，但存在 4 处结构性断链：
1. **负向学习空转**：`taste.py` 中所有 `neg_delta` 均为 `0.0`，`irrelevant` / `too_shallow` 不写负概念分，导致 `suppressed_concepts` 与 `intelligence.py` 的 0-Token 抑制降噪闸门始终无效。
2. **伴读隐式误标**：`api/reading_reports.py` 在伴读结束或外部导入后直接调用 `usage.record_candidate_reading`，默认把所有伴读记成“有价值”，且未通知 `TasteModel`。
3. **睡梦与画像割裂且几乎无感**：`sleep_review.py` 产出的 `reviews`（`high / low / uncertain / needs_deeper`）与 `source_focus()` 未回写 `TasteModel`，前端仅在设置页最底部显示一行汇总数字，用户看不到到底分析了哪些文章、改了什么规则；同时 `main.py` 后台任务写死了 `taste.evolve_if_due(use_model=False)`，自动条款归纳从未在后台运行。
4. **多通道行为与白盒控制缺失**：MCP 调取、探针闭环、深度情报、智库自然动作未入账；抽屉缺少条款行内编辑、深度底线手动调节与版本一键回滚。

V5.1 通过**四项核心架构收敛**一次性打通闭环：
- **日间快回响（0 Token，毫秒级）**：伴读三档评价（高价值 / 一般价值 / 无价值）、首页轻反馈、一键入库、工坊引用直接微调权重并即时给出 UI 反馈。
- **夜间睡梦深巩固（1 次受控预算 LLM 调用）**：由 `SleepReview` 统一消化全天显式/隐式账本事件，产出精准标准化概念、深度水位校准、自然语言筛选条款更新、信源域名画像与补充搜索，并回写 `TasteModel` 新版本。
- **变更全程有迹可寻（Audit Trail & Diff）**：每次睡梦更新都落盘结构化变更账单（`change_log_json`），顶栏画像按钮亮起轻量「昨夜更新」提示，点开即可逐项查看“改了什么、依据哪篇文章”，且支持单条撤销或整版回滚。
- **P01 隐私物理守恒**：所有 `visibility != 'public_source'`（即 `local_only`）文档的评价与追问**严禁**写入外发给公网模型的 `concept_weights`、`editorial_rules` 或 `sleep_review_queries`。

## 2. 核心设计一：全站统一三档价值标尺与伴读/智库评价体系

### 2.1 为什么正式取消「低价值」档位？
全站统一收敛为 **3 档价值（高价值 / 一般价值 / 无价值）+ 1 个正交维度（深度校准）**，**不再保留「低价值」档位**：
- **消除决策犹豫**：用户日常很难区分“低价值”和“无价值”。有一点参考背景但增量有限 → 归入 **一般价值**；看了浪费时间、偏题、营销水文 → 归入 **无价值**。
- **统一前后端与睡梦口径**：消除现有 `SignalCard.tsx`（“剔除低价值”）、`sleep_review.py`（`high / valuable / uncertain / low`）、`usage.py`（`useful / irrelevant`）三套命名打架的问题；`SignalCard.tsx` 左滑文案同步改为「松手剔除（无价值）」。
- **深度与价值严格解耦**：「已知」「太浅」「证据不足」属于**方向正确但深度不够**，绝不归入低价值/无价值，只负责抬高该专题的 `depth_floor`。

### 2.2 全站行为统一价值分级总表（唯一权威口径）

| 统一分级 | 涵盖的全站用户行为（精确来源） | `TasteModel` 权重更新（仅 `public_source`） | `SleepReview` 与信源 SNR 联动 |
|---|---|---|---|
| **🔥 高价值**<br>（`high_value`） | • **AI 伴读**：点击「🔥 高价值」<br>• **智库**：升格 L3 权威（`verify_l3`）、伴读后收入智库<br>• **工坊**：插入证据引用（`cited_in_output`）、定稿最终保留的引用<br>• **深度情报**：点击保留（`/deep-intel/{id}/keep`）<br>• **MCP**：外部 Agent 真实调取（`mcp_fetched`） | • 概念 `pos += 1.5 ~ 2.0`<br>• 信息形态 `pos += 1.0 ~ 1.2`<br>• 专题/领域 `affinity += 0.04 ~ 0.06`（上限 `1.0`），`trend = "up"` | 纳入高价值正样本；**允许**睡梦派生延伸补充搜索；强正向拉高信源 SNR |
| **👌 一般价值**<br>（`medium_value`） | • **AI 伴读**：点击「👌 一般价值」<br>• **今日/发现页**：未伴读直接顺手「+ 收入智库（L2）」、点「👍 有启发（`useful`）」<br>• **智库 / 问答**：有据问答引用（`cited_in_answer`）、打开原文阅读（`opened_original`） | • 伴读评一般价值：**中性校准**（`pos += 0.15`，不升热度，防平庸文污染）<br>• 顺手入库 L2 / 点赞：轻度正向（`pos += 0.6`，`affinity += 0.02`），待精读后由显式评价覆盖 | 记为中性/温和正样本；**不触发**睡梦延伸搜索；信源 SNR 保持中性或微正 |
| **✕ 无价值**<br>（`no_value`） | • **AI 伴读**：点击「✕ 无价值」<br>• **今日/发现页**：点「✕ 剔除 / 不相关（`irrelevant`）」或左滑剔除<br>• **智库**：撤回（`retract`）、归档清理误收文章<br>• **深度情报**：点击丢弃（`/deep-intel/{id}/dismiss`）<br>• **探针**：拒绝 AI 推荐探针（`questions/dismiss`） | • **激活负向纠偏**：非保护概念 `neg += 1.0 ~ 1.2`（命中用户 `high_keywords` 或锁定 `domain_branches` 的词**免扣**，防误杀核心领域词）<br>• 信息形态 `neg += 0.6 ~ 0.8`<br>• 连续 2 次同专题无价值时 `affinity -= 0.03` | 纳入反面样本用于睡梦对比提炼降噪条款；**禁止**派生补充搜索；拉低信源 SNR；发现页候选同步标 `dismissed = 1` |
| **📐 正交维度：深度校准**<br>（不归入价值高低） | • **今日/发现页**：点「✓ 已知（`known`）」、「↓ 太浅（`too_shallow`）」<br>• **问题探针**：点「证据不足（`insufficient`）」<br>• **伴读评价**：选「一般价值」且附带“已知/太浅”理由 | • **绝不扣核心技术概念负分，不降主题热度**<br>• `known`：`depth_floor += 0.4`，概念 `pos += 0.3`<br>• `too_shallow` / `insufficient`：`depth_floor += 0.5`，仅对浅层信息形态写 `neg += 0.4` | `known` 对信源中性；`too_shallow` / `insufficient` 触发睡梦 `deeper = True`，驱动检索更深实测证据并拉低水文信源 SNR |

> **覆盖优先级铁律**：**显式三档评价 > 隐式/顺手行为**。例如：你在发现页未细看顺手点了「+ 收入智库（L2）」（先按 `一般价值+` 记 `pos += 0.6`），几天后在智库伴读完点「✕ 无价值」，系统会**自动撤销原正分并写入无价值负分**，且顺手提供「移入归档 / 撤回」按钮；若伴读完点「🔥 高价值」，则补足至高价值权重。

> **关键修复**：修改 `backend/mica/api/reading_reports.py`（L78、L224、L240、L281），伴读完成或导入外部报告时不再自动调用 `usage.record_candidate_reading` 记为正向价值，改为写入中性 `usage_events(action="reading_completed", weight=0.0)`；只有用户显式评价或收入智库时才记价值。

### 2.3 伴读与智库场景交互规范

| 使用场景 | 评价形态 | 是否写入外发 `TasteModel` | 资产与流程联动 |
|---|---|---|---|
| **发现/简报 → AI 伴读**（内置流式 / Chrome Gemini 导入） | 报告底部吸底评价栏：`[🔥 高价值]` `[👌 一般价值]` `[✕ 无价值]`（可选填简短理由）；未评关闭/切换时弹出一次轻量非阻断提醒条（含「跳过」） | **是**（均属 `public_source`） | • 高价值：高亮「一键收入智库」<br>• 无价值：自动标 `dismissed` 移出推荐流 |
| **智库 → AI 伴读（公开来源）** | 复用同一伴读底部评价栏；若该文在发现/简报页已评过，**直接继承展示原结果**（可点击修改，不重复催促） | **是** | • 高价值：顺手提供「升格 L3 权威」<br>• 无价值：顺手提供「移入历史归档 / 撤回（retract）」 |
| **智库 → AI 伴读（`local_only` 私有资料）** | 同上，旁注「私有资料评价仅用于本机智库分级，不外发概念」 | **否（P01 硬红线）** | 仅写入本机资产价值等级，用于智库排序/置顶/归档 |
| **智库普通阅读 / 查资料**（未开伴读） | **不弹窗催促**；顶栏展示静默静态徽章（已评显示等级，未评显示可点的「标记价值」） | 仅 `public_source` 允许 | `verify_l3`、`retract`、`archive` 等自然动作自动映射进统一价值分级表 |

### 2.4 SQLite 增量表与 API 契约

#### 增量表结构（零破坏迁移）
```sql
-- 1. 跨页统一的阅读价值评价表（按 article_key 去重，发现页与智库页自动继承同步）
CREATE TABLE IF NOT EXISTS reading_evaluations (
    article_key TEXT PRIMARY KEY,           -- 公开文章用规范化 URL，local_only 用 item_id
    target_type TEXT NOT NULL,              -- candidate | item | knowledge_page | signal_cluster
    target_id TEXT NOT NULL,
    visibility TEXT NOT NULL DEFAULT 'public_source', -- public_source | local_only
    rating TEXT NOT NULL CHECK(rating IN ('high_value','medium_value','no_value')),
    reason TEXT NOT NULL DEFAULT '',
    concepts_json TEXT NOT NULL DEFAULT '[]', -- 伴读报告或 Stage 1 提取的标准化概念词
    domain TEXT NOT NULL DEFAULT '',
    topic_branch TEXT NOT NULL DEFAULT '',
    taste_applied INTEGER NOT NULL DEFAULT 0, -- 是否已同步进 TasteModel（local_only 恒为 0）
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);
CREATE INDEX IF NOT EXISTS idx_reading_eval_target ON reading_evaluations(target_type, target_id);
CREATE INDEX IF NOT EXISTS idx_reading_eval_updated ON reading_evaluations(updated_at DESC);

-- 2. usage_events 扩展隐私标记列（默认 'public_source'，兼容存量数据）
ALTER TABLE usage_events ADD COLUMN visibility TEXT NOT NULL DEFAULT 'public_source';

-- 3. taste_models 扩展变更来源与结构化 Diff 留痕列（供睡梦更新可追溯与已读状态判断）
ALTER TABLE taste_models ADD COLUMN source TEXT NOT NULL DEFAULT 'realtime_feedback';
-- source 枚举：bootstrap | realtime_feedback | sleep_consolidation | manual_edit | rollback
ALTER TABLE taste_models ADD COLUMN change_log_json TEXT NOT NULL DEFAULT '{}';
ALTER TABLE taste_models ADD COLUMN acknowledged_at TEXT; -- 用户打开抽屉查看睡梦更新后写入时间戳
```

#### 新增 REST 接口（`backend/mica/api/reading_reports.py` & `api/knowledge.py`）
- `POST /api/v1/reader/{target_type}/{target_id}/evaluate`
  - Request Body：`{ "rating": "high_value" | "medium_value" | "no_value", "reason"?: string }`
  - 行为：
    1. 解析 `article_key` 与 `visibility`；若此前已有评价或存在顺手入库默认加分，先对旧权重执行对称逆向撤销（保持幂等与显式覆盖优先）。
    2. Upsert `reading_evaluations`，并写入 `feedback_records`（`actor="user"`，`verdict=rating`）。
    3. 当且仅当 `visibility == "public_source"` 时，调用 `taste.apply_signal_feedback(...)` 更新画像并返回最新 `taste_revision` 与人类可读 `effect`。
    4. 若 `target_type == "candidate"` 且 `rating == "no_value"`，同步标记关联 `signal_clusters.dismissed = 1`。
  - Response：`{ "evaluation": {...}, "taste_revision": number | null, "effect": string }`
- `GET /api/v1/reader/{target_type}/{target_id}/workspace` 响应新增 `evaluation` 字段，前端打开伴读或智库详情时直接回显已有评价状态。

## 3. 核心设计二：每日睡梦（`SleepReview`）升级为认知画像夜间巩固引擎

### 3.1 调度收敛（消除双脑空转）
- 移除 `backend/mica/main.py`（L334）中 `taste.evolve_if_due(use_model=False)` 的孤立调用，改为：
  - **日间**：轻量实时更新（`apply_signal_feedback`）。
  - **夜间「每日睡梦」**（`discovery.sleep_due()` → `SleepReview.run()`）：在完成每日复盘后，**自动触发一次 `taste.consolidate_from_sleep(...)`**，完成权重重算、概念提纯与未锁定条款归纳。
  - **手动触发**：抽屉点击「重新提炼」（`POST /taste-model/evolve`）仍保留，直接复用同一套基于 30 天账本的幂等重算 + 可选 LLM 条款归纳逻辑。

### 3.2 睡梦巩固的四项职责与扩展输出协议

在 `backend/mica/knowledge/sleep_review.py` 中，保持受控 Token 预算（放宽至 `INPUT_BUDGET = 4500`、`OUTPUT_BUDGET = 900`，单次成本仍控制在极低水平），将 `_PROMPT` 的 JSON 输出统一对齐三档价值枚举（`high_value | medium_value | no_value`），并扩展为 4 个结构化块：

```json
{
  "reviews": [[1, "high_value", true], [2, "no_value", false]],
  "searches": [
    {"query": "CPO 448G SerDes power dissipation benchmark", "refs": [1], "reason": "补齐功耗实测对比"}
  ],
  "taste_updates": {
    "prefer_concepts": ["448g-serdes", "cpo-thermal"],
    "suppress_concepts": ["ai-funding-roundup", "generic-intro"],
    "depth_adjustments": [
      {"topic": "光电互连与CPO", "delta": 0.3, "reason": "多篇基础综述被评一般/已知"}
    ],
    "editorial_rules": [
      {
        "polarity": "prefer",
        "text": "优先包含实测功耗(pJ/bit)、误码率或硬件拓扑边界的一手数据",
        "evidence": "由今日 2 篇高价值伴读与 1 次工坊引用归纳"
      }
    ]
  }
}
```

#### 睡梦巩固引擎的 4 项硬性校验（防幻觉与防震荡）
1. **概念白名单与保护校验**：`suppress_concepts` 中若命中用户 `high_keywords` 或锁定 `domain_branches`，后端强制剔除；概念词做统一归一化（小写、连字符标准化、中英同义合并）。
2. **锁定条款绝对不可变**：`taste.consolidate_from_sleep()` 只替换 `locked = False` 的自动条款（上限 4 条），用户 `locked = True` 的条款**严禁覆盖或删除**。
3. **昨夜睡梦搜索的二阶 ROI 自省**：统计过去 7 天 `sleep_review_queries` 拉回的候选文章评价分布——若某 `query` 拉回的文章中 `no_value` ≥ 2 篇且 `high_value` = 0，自动将其对应关键词写入短期冷却集（7 天内不重复派生同类搜索），并轻度下调该探索方向权重。
4. **信源域名画像回写**：将 `sleep_review.source_focus()` 提取的高产出域名（`proven_hosts`）与高频产出 `no_value` 的低质域名（`noisy_hosts`）同步写入 `TasteModel.source_signals`，供 `briefing.py` 与 `source_recommendations.py` 共享消费。

### 3.3 30 天账本幂等重算（彻底解决重复衰减与饿死 Bug）
重构 `taste.py` 中的权重演化算法：
- 不再对当前快照做原地累乘 `affinity * decay_factor`（解决连点「重新提炼」导致权重归零、或每日反馈导致 `hours_elapsed < 24` 饿死衰减的问题）。
- 改为**基于过去 30 天有效未撤销的 `usage_events` + `feedback_records` + `reading_evaluations`（仅 `visibility='public_source'`）按各自时间戳 `exp(-DECAY_LAMBDA * age_days)` 幂等重算**，叠加静态 `profile.domains` 基础底分与用户显式锁定覆盖值，保证同一天重算 10 次结果完全一致。

### 3.4 睡梦更新留痕与“有迹可寻”Diff 审计规范（杜绝黑盒无感更新）

为确保每次睡梦更新都**看得见、查得到依据、随时可反悔**，建立三层留痕机制：

1. **结构化变更账单（落盘 `taste_models.change_log_json`）**：
   每次 `sleep_consolidation` 生成新 revision 时，与上一活跃 revision 做确定性 Diff 并持久化：
   ```json
   {
     "sleep_day": "2026-12-01",
     "from_revision": 14,
     "to_revision": 15,
     "reviewed_articles": [
       {"title": "448G PAM4 SerDes 功耗实测边界", "rating": "high_value", "verdict": "high_value"}
     ],
     "concepts_added_prefer": ["448g-serdes", "cpo-thermal"],
     "concepts_added_suppress": ["ai-funding-roundup"],
     "depth_changes": [
       {"topic": "光电互连与CPO", "before": 2.5, "after": 2.8, "reason": "多篇基础综述被评一般/已知"}
     ],
     "rules_added": [{"id": "r_15", "polarity": "prefer", "text": "优先包含实测功耗(pJ/bit)...", "evidence": "..."}],
     "rules_removed": [{"id": "r_09", "text": "..."}],
     "searches_spawned": [{"query": "CPO 448G SerDes power dissipation benchmark", "reason": "补齐功耗实测对比"}],
     "hosts_promoted": ["ieee.org"],
     "hosts_demoted": ["example-pr.com"]
   }
   ```
2. **专用查询与已读确认接口（`backend/mica/api/briefing.py`）**：
   - `GET /api/v1/taste-model` 响应新增 `unseen_sleep_update` 字段（若最新 `source='sleep_consolidation'` 且 `acknowledged_at IS NULL`，返回该次 `change_log` 摘要）。
   - `POST /api/v1/taste-model/acknowledge`：用户打开抽屉查看变更明细后标记已读，消除顶栏红/蓝点。
   - `GET /api/v1/taste-model/sleep-log?limit=7`：返回近 7 次睡梦巩固的完整留痕记录。
3. **前端三处“有迹可寻”触达**：
   - **全局顶栏/侧栏 `✦ 认知画像` 入口（`WorkspaceShell.tsx`）**：当 `unseen_sleep_update` 存在时亮起克制的深蓝小圆点与悬浮提示「昨夜睡梦更新了画像（v14 → v15）」。
   - **认知画像抽屉顶部（`TasteModelDrawer.tsx`）**：置顶一张可折叠的**「🌙 昨夜睡梦巩固明细（rev.14 → rev.15）」**卡片，清晰列出：复盘了哪几篇、新增了哪些偏好/降噪词、调高了哪个深度底线、更新了哪条筛选条款、派生了哪条补充搜索；每条新增概念/条款旁直接挂「撤销」按钮，右上角提供「一键回滚到 v14」。
   - **发现设置页睡梦卡片（`DiscoverySettings.tsx`）**：保留简洁汇总行，同时支持点击「查看本次更新明细」直接展开 `change_log` 或跳转打开认知画像抽屉。

## 4. 核心设计三：全站 6 处遗漏学习闭环接入清单

统一通过 `usage.py` 记账（全部携带 `visibility` 字段），按快/慢双轨汇入 `TasteModel`：

| 模块与源码位置 | 触发动作 | 轨道 | 对画像与睡梦的具体贡献 |
|---|---|---|---|
| **1. 简报撤回与负反馈**<br>`briefing.py`、`taste.py` | • `irrelevant` / `too_shallow`<br>• `restore_signal`（撤回误剔除） | 日间实时 | 修复 `irrelevant` 负概念分（`neg += 1.0`）；`restore_signal` 同步撤销对应 `feedback_records` 并触发幂等回滚，不留脏权重 |
| **2. 问题探针闭环**<br>`api/questions.py` | • `insufficient`（证据不足）<br>• `dismiss`（拒绝建议探针）<br>• `answer / archive`（问题闭环） | 夜间睡梦 | `insufficient` 抬升对应专题 `depth_floor +0.3` 并驱动睡梦深挖；`dismiss` 记负向兴趣边界；`answer / archive` 解除短期高热锚点防旧题刷屏 |
| **3. 深度情报**<br>`api/sources.py` | • `/deep-intel/{id}/keep`<br>• `/deep-intel/{id}/dismiss` | 日间实时 | `keep` 视同 `high_value`（概念 `pos += 1.5`）；`dismiss` 视同 `no_value`（概念 `neg += 1.0`） |
| **4. 伴读追问 & 有据问答**<br>`api/knowledge.py`、`chat.py` | • `reader/chat` 手动追问<br>• `qa_miss` 知识缺口 | 夜间睡梦 | 仅限 `public_source` 文档的追问词与 `qa_miss` 脱敏查询词，在睡梦中聚合为短期关注锚点或探针建议 |
| **5. 工坊选题与定稿**<br>`api/studio.py` | • `studio/ideas` 采纳 / 删除<br>• `finalize` 定稿 / `wechat-draft` | 日间实时 + 夜间睡梦 | 定稿中最终保留的公开引用页给予最高正权重（`pos += 2.0`）；被删除/忽略的 AI 选题方向在睡梦中记轻度负反馈 |
| **6. MCP、配置同步与沉默疲劳**<br>`mcp_server.py`、`api/workspace.py`、`api/sources.py` | • `mcp_fetched` / `mcp_miss`<br>• `profile.activate`、信源锁/停、增删 `domain_branches`<br>• 连续 3 天曝光零交互 | 配置即时同步；MCP 与沉默疲劳走夜间睡梦 | • `profile.activate` 与 `domain_branches` 变更即时增量同步 `TasteModel.topics`<br>• MCP 消费与缺口在睡梦中提升实用刚需权重<br>• 连续 3 天 T1 曝光无交互的概念在睡梦中执行温和降温（`affinity * 0.92`） |

## 5. 核心设计四：精度提纯与白盒抽屉体验补齐

### 5.1 算法精度升级
- **LLM 顺手提取标准化概念**：在 `intelligence.py`（Stage 1 筛选）与 `reading_reports.py`（伴读报告）输出结构中顺手增加 `concepts: string[]`（2–5 个标准化中英术语），0 额外调用成本；`extract_concepts` 正则仅作为无 LLM 降级兜底。
- **专题级（`topic_branch`）粒度下沉**：`TasteModel.topics` 兼容 `domain` 与 `domain_branches`，当信号命中具体 `topic_branch` 时，独立维护该专题的 `affinity` 与 `depth_floor`，不再让大领域下不同子方向互相污染。
- **深度底线支持双向调节**：支持时间缓慢回落（30 天无交互向默认水位回调 `0.2`）+ 用户在抽屉中手动点击调节 L1–L4，消除“永久锁死 L4”痛点。
- **探索槽配额真正生效**：`briefing.py` 读取 `taste_state["exploration_quota"]`（支持 `0% / 10% / 20% / 30%`），不再硬编码固定 1 条。

### 5.2 白盒抽屉（`TasteModelDrawer.tsx`）与 API 补齐
- **新增接口（`backend/mica/api/briefing.py`）**：
  - `PATCH /api/v1/taste-model/preferences`：手动调节单主题 `depth_floor`（1–4）、隐藏/置顶主题、修改 `exploration_quota`、手动新增偏好/降噪概念或一键翻转概念极性（偏好 ↔ 降噪）。
  - `GET /api/v1/taste-model/history`：返回近 10 个 `taste_models` 历史快照摘要（版本号、时间、触发来源 `source`、变更摘要）。
  - `POST /api/v1/taste-model/rollback`：指定 `target_revision` 一键回滚（生成新 revision 保留审计轨迹）。
- **前端抽屉完善（`frontend/src/workspace/TasteModelDrawer.tsx`）**：
  1. **筛选准则支持行内编辑**（编辑文案与极性），不再只能删掉重写。
  2. **主题区支持展开全部**（移除 `.slice(0, 6)` 截断），每行支持一键点击切换深度底线（L1–L4），顶栏探索槽配额改为可切换分段按钮（`0% / 10% / 20%`）。
  3. **概念区支持手动添加偏好/抑制词、一键翻转极性**；信息形态偏好区补齐遗忘按钮。
  4. **新增「🌙 昨夜睡梦巩固明细」与「当前追踪锚点（`active_anchors`）」展示区**，睡梦变更条目支持单条撤销。
  5. **顶栏新增「历史版本 / 回滚」入口**，以及修复 L290 与 L363 标题编号重复为 `3.` 的小缺陷（改为 `1. / 2. / 3. / 4. / 5.`）。

## 6. 分阶段实施路线图与验收标准

| 阶段 | 实施范围（精确文件） | 可独立验收的完成标准（DoD） |
|---|---|---|
| **Stage 1：伴读三档评价 + 负向学习止血** | `usage.py`、`taste.py`、`api/reading_reports.py`、`api/briefing.py`、`briefing.py`、`TechnicalReading.tsx`、`GeminiReading.tsx`、`LibraryView.tsx`、`SignalCard.tsx`、`types.ts` | 1. 伴读完成后底部固定三档评价栏，未评退出出现轻量提醒；发现页评完入库后，智库详情自动继承原评价。<br>2. 点「无价值」或「剔除/不相关」后，抽屉「自动降噪」区立即出现对应概念，`intelligence.py` 0-Token 闸门实测拦截含该概念的新候选，且不误杀 `high_keywords`。<br>3. 未伴读顺手入库 L2 按一般价值（偏正）记分；伴读评无价值后自动覆盖原正分并扣负分；`local_only` 文档评价不写入 `TasteModel.concept_weights`（P01 单元测试覆盖）。<br>4. 撤销误剔除（`restore_signal`）或修改评价后，权重幂等回滚无残留。 |
| **Stage 2：睡梦巩固引擎 + 变更留痕 + 全站账本合龙** | `sleep_review.py`、`taste.py`、`discovery.py`、`main.py`、`intelligence.py`、`mcp_server.py`、`api/{briefing,questions,sources,studio,workspace}.py`、`DiscoverySettings.tsx`、`WorkspaceShell.tsx` | 1. `SleepReview.run()` 自动产出 `taste_updates` 与结构化 `change_log_json` 并生成新 `taste_models` revision，未锁定条款自动更新、锁定条款 100% 保留。<br>2. 睡梦更新后顶栏画像按钮出现轻量未读提示，点开可逐项查看复盘文章、概念增减、底线变化、条款变更与派生搜索，支持标记已读。<br>3. 连续调用 3 次 `evolve_if_due(force=True)`，权重数值保持幂等不发生重复衰减。<br>4. `profile.activate()`、探针 `insufficient/archive`、深度情报 `keep/dismiss`、MCP `fetched/miss` 均写入账本并在睡梦巩固后体现在画像中。 |
| **Stage 3：白盒抽屉控制权与版本回滚** | `api/briefing.py`、`taste.py`、`TasteModelDrawer.tsx`、`briefing.py` | 1. 抽屉支持条款行内编辑、主题深度底线手动调节（L1–L4）、展开全部主题、手动增删/翻转概念、探索槽配额调节（并在 `briefing.py` 生效）。<br>2. 支持查看近 10 个版本历史、睡梦巩固历史与一键回滚。<br>3. 无 LLM 配置时，全链路（伴读评价 → 账本重算 → 规则过滤 → 简报排序）完全可用且零报错。 |

## 附录 A：Stage 1 可直接交给 `agy` / `codex` 执行的编码 Prompt

> 将下方整段指令直接复制给 `agy` 或 `codex` 即可启动 Stage 1 实施。

```text
请严格按照 docs/Mica_V5.1_Taste_Sleep_Loop_Spec.md 的 Stage 1 范围，在当前 Mica 仓库中实现「全站三档价值标尺（取消低价值）+ AI 伴读三档评价 + 认知画像负向学习止血 + 跨页评价继承 + P01 隐私隔离」，不要越界修改 Stage 2/3 模块。

必须完成的改动清单：
1. 数据库与 UsageStore（backend/mica/knowledge/usage.py）：
   - 在 open() 中以零破坏方式新建 `reading_evaluations` 表（字段见规格书 §2.4）及索引；为 `usage_events` 安全追加 `visibility TEXT NOT NULL DEFAULT 'public_source'` 列。
   - 扩展 `FEEDBACK_VERDICTS` 支持 `high_value`、`medium_value`、`no_value`。
   - 提供 `save_reading_evaluation(...)` 与 `get_reading_evaluation(target_type, target_id)` 方法：按 `article_key`（公开来源用规范化 URL，local_only 用 item_id）去重，确保发现页伴读评价后收入智库，智库打开同一篇自动继承评价；支持重复评价时返回旧 rating 以便上层幂等修正。

2. 伴读 API 与取消隐式误标（backend/mica/api/reading_reports.py & api/knowledge.py）：
   - 修改 `reading_report`、`reading_workspace`、`reading_external_report`、`reading_stream`：伴读完成/导入外部报告时不再自动调用 `usage.record_candidate_reading` 记为正向价值，改为记录中性 `usage_events(action="reading_completed", weight=0.0, visibility=...)`。
   - 新增路由 `POST /api/v1/reader/{target_type}/{target_id}/evaluate`，接收 `{rating: "high_value"|"medium_value"|"no_value", reason?: string}`：
     * 写入 `reading_evaluations` 与 `feedback_records`（actor="user"）；
     * 仅当 `visibility == "public_source"` 时调用 `taste.apply_signal_feedback(...)`（遵循“显式评价 > 顺手行为”，若此前已有不同 rating 或顺手入库默认加分，先做逆向抵消再施加新权重）；
     * `local_only` 文档严禁调用 `taste.apply_signal_feedback`（P01 红线），返回 `taste_revision: null` 与明确提示文案；
     * 若 `target_type == "candidate"` 且 `rating == "no_value"`，同步将关联的 `signal_clusters.dismissed` 置为 1。
   - 在 `GET /api/v1/reader/{target_type}/{target_id}/workspace` 响应中附带 `evaluation` 字段。

3. 认知画像负向学习止血与撤回回滚（backend/mica/knowledge/taste.py & briefing.py）：
   - 在 `taste.py` 的 `apply_signal_feedback` 中严格按规格书 §2.2 总表实现：
     * `high_value`（含伴读高价值、verify_l3、伴读后入库）: concepts pos += 1.5, signal_type pos += 1.0, affinity += 0.04；
     * `medium_value`（伴读一般价值）: concepts pos += 0.15, affinity 不变（若 reason 含“浅/已知”则 depth_floor += 0.2）；
     * `kept_to_vault`（未伴读顺手入库 L2）: 调为一般价值偏正（concepts pos += 0.6, signal_type pos += 0.4, affinity += 0.02），后续可被显式三档评价覆盖；
     * `no_value` / `irrelevant`（伴读无价值、发现页剔除）: 对非保护概念写入 neg += 1.2 / 1.0（保护集 = 当前 `high_keywords` 与 `domain_branches` 锁定词，免扣防误杀），signal_type neg += 0.8 / 0.6；
     * `too_shallow`（正交深度校准，不扣概念分）: depth_floor += 0.5 且仅对对应 signal_type 写入 neg += 0.4。
   - 支持 `reverse_feedback(...)` 或修改评价时的对称权重撤销；在 `briefing.py` 的 `restore_signal` 撤销 `irrelevant` 时同步回滚 `taste` 权重。

4. 前端伴读评价栏、文案统一与智库静默继承（frontend/src/workspace/TechnicalReading.tsx, GeminiReading.tsx, LibraryView.tsx, ItemDetailView.tsx, SignalCard.tsx, types.ts）：
   - 在 `SignalCard.tsx` 将左滑提示文案「松手剔除低价值」统一改为「松手剔除（无价值）」。
   - 在 `TechnicalReading.tsx`（内置伴读完成/有缓存报告底部）与 `GeminiReading.tsx`（外部伴读导入保存后底部）固定三档评价栏：`[🔥 高价值]` `[👌 一般价值]` `[✕ 无价值]` + 可选简短理由输入；点击后即时展示后端返回的 `effect`（`local_only` 时明确提示“仅用于本机智库分级，不外发概念”）。
   - 未评价就关闭伴读抽屉时，展示一次轻量非阻断提醒条（含三档快捷按钮与「跳过」）。
   - 在 `LibraryView.tsx`（`KnowledgeDetailView`）与 `ItemDetailView.tsx` 顶栏展示静默价值徽章（已评回显等级并支持修改，未评可点选，绝不弹窗打扰）。

5. 验证要求：
   - 编写并运行后端单元测试，覆盖：① `no_value` / `irrelevant` 正确生成 `suppressed_concepts` 且不误杀 `high_keywords`；② `too_shallow` 只提 `depth_floor` 不扣概念分；③ 顺手入库后再评 `no_value` 正确覆盖撤销原正分；④ `local_only` 评价物理不写入 `taste_models`；⑤ 发现页评价后在智库按同一 `article_key` 继承；⑥ `restore_signal` 幂等回滚无残留。
   - 运行前端 `npm run build` / `tsc --noEmit` 确保零类型错误。
```

## 附录 B：Stage 2 可直接交给 `agy` / `codex` 执行的编码 Prompt

> 在 Stage 1 验收通过后，将下方整段指令复制给 `agy` 或 `codex` 执行 Stage 2（睡梦巩固引擎 + 变更留痕 Diff + 30 天账本幂等重算 + 全站账本合龙）。

```text
请严格按照 docs/Mica_V5.1_Taste_Sleep_Loop_Spec.md 的 Stage 2 范围，在已完成 Stage 1 的 Mica 仓库中实现「每日睡梦（SleepReview）夜间巩固引擎 + 睡梦变更留痕与未读回执 + 30 天账本幂等重算 + MCP/探针/深度情报/配置同步合龙」，不要越界修改 Stage 3 抽屉编辑功能。

必须完成的改动清单：
1. 数据库迁移与结构化留痕（backend/mica/knowledge/taste.py）：
   - 在 `taste.open()` 中以零破坏方式为 `taste_models` 追加列：`source TEXT NOT NULL DEFAULT 'realtime_feedback'`、`change_log_json TEXT NOT NULL DEFAULT '{}'`、`acknowledged_at TEXT`。
   - 重构 `evolve_if_due(...)` 为**基于过去 30 天有效未撤销账本的幂等重算**：读取 `usage_events`、`feedback_records`、`reading_evaluations`（仅 `visibility='public_source'`），按各自时间戳 `exp(-DECAY_LAMBDA * age_days)` 叠加静态 `profile.domains` 基础底分重算 `topics` / `concept_weights` / `signal_type_weights`，彻底废除对旧快照的原地累乘衰减（保证连续调用 3 次结果完全一致）。
   - 新增 `consolidate_from_sleep(sleep_day, reviewed_articles, taste_updates, searches_spawned, source_signals)`：
     * 对 `suppress_concepts` 执行保护过滤（命中 `high_keywords` 或锁定 `domain_branches` 强制剔除）；
     * 只替换 `locked=False` 的自动条款（上限 4 条），用户 `locked=True` 的条款绝对不可覆盖或删除；
     * 与上一活跃 revision 做确定性 Diff，生成 `change_log_json`（含 `from_revision`、`to_revision`、`reviewed_articles`、`concepts_added_prefer`、`concepts_added_suppress`、`depth_changes`、`rules_added`、`rules_removed`、`searches_spawned`、`hosts_promoted`、`hosts_demoted`），以 `source='sleep_consolidation'`、`acknowledged_at=NULL` 提交新 revision。
   - 新增 `sync_static_profile()`：供 `profile.activate()` 与 `domain_branches` 增删时增量同步新增/移除的领域与专题到 `TasteModel.topics`。
   - 新增 `acknowledge_sleep_update()` 与 `sleep_logs(limit=7)` 方法；在 `current()` 返回中附带 `unseen_sleep_update`（若最新活跃版为未读的 `sleep_consolidation`）。

2. 每日睡梦升级与调度收敛（backend/mica/knowledge/sleep_review.py, discovery.py, main.py）：
   - 移除 `main.py`（L334）中孤立的 `("维护个人认知画像权重", lambda _: taste.evolve_if_due(use_model=False))`，由 `discovery.sleep_due()` 夜间统一驱动巩固（抽屉手动「重新提炼」接口保持可用）。
   - 将 `SleepReview` 的 `_PROMPT` 与 `_decode()` 升级为规格书 §3.2 协议（`INPUT_BUDGET=4500`, `OUTPUT_BUDGET=900`），三档评价统一对齐 `high_value | medium_value | no_value`，解析并校验 `taste_updates`（`prefer_concepts`、`suppress_concepts`、`depth_adjustments`、`editorial_rules`）。
   - 补齐昨夜睡梦搜索二阶 ROI 自省：统计近 7 天 `sleep_review_queries` 拉回候选的 `reading_evaluations` / `feedback_records`，若某 query 产出 `no_value >= 2` 且 `high_value == 0`，写入 7 天冷却集不再重复派生同类检索词。
   - `SleepReview.run()` 成功后，调用 `taste.consolidate_from_sleep(...)` 落盘新 revision 与 `change_log_json`；无 LLM 配置时自动降级为纯 30 天账本幂等重算，不报错。

3. 补齐核心外部信号通道入账（backend/mica/mcp_server.py, api/questions.py, api/sources.py, api/workspace.py）：
   - `mcp_server.py`：`mcp_fetched` 与 `mcp_miss` 写入 `usage_events`（带 `visibility` 标记，`local_only` 严禁进外发概念），在夜间睡梦与 30 天账本重算中被消费。
   - `api/questions.py`：探针 `insufficient` 记深度校准事件（驱动 `depth_floor +0.3` 与睡梦深挖）；`dismiss` 记负向兴趣边界；`answer` / `archive` 及时从 `active_anchors` 移除防旧课题刷屏。
   - `api/sources.py`：深度情报 `/deep-intel/{id}/keep` 与 `/dismiss` 分别按 `high_value` / `no_value` 入账并触发 `taste.apply_signal_feedback`；增删 `domain_branches` 调用 `taste.sync_static_profile()`。
   - `api/workspace.py`：`activate_profile` 成功后调用 `taste.sync_static_profile()`。

4. 留痕 API 与前端“有迹可寻”触达（backend/mica/api/briefing.py, frontend/src/workspace/WorkspaceShell.tsx, TasteModelDrawer.tsx, DiscoverySettings.tsx, types.ts）：
   - 在 `api/briefing.py` 新增：`POST /api/v1/taste-model/acknowledge` 与 `GET /api/v1/taste-model/sleep-log`。
   - `WorkspaceShell.tsx`：当 `unseen_sleep_update` 存在时，在「认知画像」入口旁显示深蓝未读圆点与提示「昨夜睡梦更新了画像（vN → vM）」。
   - `TasteModelDrawer.tsx`：顶部置顶可折叠的「🌙 昨夜睡梦巩固明细」卡片，清晰展示本次复盘文章、新增偏好/降噪词、深度底线变化、筛选条款变更与派生搜索；打开抽屉自动触发 `acknowledge` 消点。
   - `DiscoverySettings.tsx`：睡梦卡片保留汇总行，新增「查看本次更新明细」按钮展开 `change_log` 或跳转打开画像抽屉。

5. 验证要求：
   - 编写并运行后端单元测试，覆盖：① `SleepReview.run()` 产出 `taste_updates` 与完整 `change_log_json`，且 `locked=True` 条款 100% 保留、`high_keywords` 免于误杀；② 连续调用 3 次 `evolve_if_due(force=True)` 权重幂等不变；③ `profile.activate()`、探针 `insufficient/archive`、深度情报 `keep/dismiss`、MCP `fetched/miss` 均正确生效；④ 无 LLM 配置时降级通过。
   - 运行前端 `npm run build` / `tsc --noEmit` 确保零类型错误。
```

## 附录 C：Stage 3 可直接交给 `agy` / `codex` 执行的编码 Prompt

> 在 Stage 2 验收通过后，将下方整段指令复制给 `agy` 或 `codex` 执行 Stage 3（白盒抽屉完整控制权 + 版本历史与一键回滚 + 探索槽与专题粒度完善）。

```text
请严格按照 docs/Mica_V5.1_Taste_Sleep_Loop_Spec.md 的 Stage 3 范围，在已完成 Stage 1/2 的 Mica 仓库中补齐「白盒抽屉完整控制权 + 版本历史/一键回滚 + 探索槽配额生效 + 专题级深度底线与精度收口」。

必须完成的改动清单：
1. 后端白盒控制与回滚接口（backend/mica/knowledge/taste.py, api/briefing.py, briefing.py, intelligence.py）：
   - 在 `taste.py` 新增：
     * `update_preferences(*, revision, topic_updates=None, exploration_quota=None, add_concepts=None, flip_concept=None, forget_signal_type=None)`：带 409 乐观锁校验，支持手动设置单主题 `depth_floor`（1.0–4.0，支持调低解锁 L4）、隐藏/置顶主题、修改 `exploration_quota`（0.0 / 0.1 / 0.2 / 0.3）、手动添加偏好/降噪概念、一键翻转概念极性（偏好 ↔ 降噪）、遗忘信息形态权重，以 `source='manual_edit'` 提交新 revision。
     * `history(limit=10)`：返回近 10 个 `taste_models` 历史版本摘要（`revision`、`source`、`created_at`、`signal_count_30d`、`change_log`）。
     * `rollback(*, revision, target_revision)`：带 409 乐观锁校验，基于 `target_revision` 的 `payload_json` 生成新 revision（`source='rollback'`，`change_log_json` 记录 `{"rolled_back_to": target_revision}`），保留完整审计轨迹不删历史行。
   - 在 `api/briefing.py` 注册路由：
     * `PATCH /api/v1/taste-model/preferences`
     * `GET /api/v1/taste-model/history`
     * `POST /api/v1/taste-model/rollback`
   - 在 `briefing.py`：真正读取 `taste_state["exploration_quota"]` 控制探索槽数量（0% 时不插入探索槽，≥10% 按配额比例选取至少 1 条跨界高含金量信号）；同时优先使用信号命中的 `topic_branch` 匹配专题级 `affinity` / `depth_floor`（未命中再回退到 `domain`）。
   - 在 `intelligence.py`（Stage 1 筛选 Prompt 与解析）：顺手增加可选字段 `concepts`（2–5 个标准化中英术语），下游 `briefing.py` 与 `taste.py` 优先消费 LLM 提取的 `concepts`，无 LLM 时无缝回退至 `extract_concepts` 正则。

2. 前端白盒抽屉全面升级（frontend/src/workspace/TasteModelDrawer.tsx, types.ts）：
   - 修复 L290 与 L363 编号重复为 `3.` 的缺陷，统一梳理为清晰 5 节：`1. 动态主题与深度底线`、`2. 细粒度概念与信息形态偏好`、`3. 筛选准则（可编辑 / 锁定优先）`、`4. 当前追踪锚点（active_anchors）`、`5. 最近行为与睡梦演变记录`。
   - **主题区**：移除 `.slice(0, 6)` 截断，默认展示前 6 个并提供「展开全部 N 个主题」按钮；每行支持直接点击 L1 / L2 / L3 / L4 胶囊调节该主题深度底线；顶栏探索槽配额改为 `0% / 10% / 20%` 可点击分段切换。
   - **概念与形态区**：支持手动输入添加偏好或降噪词；每个概念胶囊旁提供「翻转极性（⇄）」与「遗忘（×）」按钮；信息形态偏好胶囊补齐「遗忘（×）」按钮。
   - **筛选准则区**：每条规则新增「编辑」按钮，支持行内修改文案与极性（`prefer / suppress`）并保存，不再只能删掉重写。
   - **昨夜睡梦明细与版本回滚**：睡梦巩固卡片内每条新增概念/条款支持单条「撤销」；抽屉顶栏新增「历史版本」切换面板，展示近 10 个版本（含来源标签：睡梦巩固 / 手动编辑 / 实时反馈 / 回滚）与「一键回滚到此版」按钮。

3. 验证要求：
   - 编写并运行后端单元测试，覆盖：① `update_preferences` 修改深度底线/探索槽配额/翻转概念极性与 409 乐观锁校验；② `history` 与 `rollback` 完整保留历史版本并正确恢复快照；③ `exploration_quota=0` 时 `briefing.py` 不生成探索槽；④ Stage 1 无 LLM 降级时仍正常回退正则概念提取。
   - 运行前端 `npm run build` / `tsc --noEmit` 确保零类型错误。
```

---

## 附录 D：初始化画像 Onboarding 三步主流程与内置知识源目录（2026-12-03 现状盘点）

> 对应实现：`frontend/src/workspace/Onboarding.tsx`、`backend/mica/knowledge/catalog.py`（内置目录）、`backend/mica/knowledge/profile.py`（画像/快照）、`backend/mica/api/sources.py`（`/catalog/domains` 路由）。本附录是**当前实现的事实清单**，后续增删行业或知识源以本附录为基线更新。

### D.1 动线总览：五步向导，主流程三步

完整步骤标签（`Onboarding.tsx` L112）：**模型配置 → 自述整理 → 关注主题 → 订阅来源 → 开始接收**。进度指示条只展示后三步（即用户视角的「选主题 → 看来源 → 确认接收」）：

| 步骤 | 界面动作 | 调用 API | 说明 |
| --- | --- | --- | --- |
| 0 模型配置 | 选择/启用模型池 | 前端 `saveModelPoolAndReturn()` | 无模型也可继续（零 token 目录匹配不依赖模型） |
| 1 自述整理 | 自由文本自述 | `POST /onboarding/interpret` | LLM 解析自述成画像草稿（职业、领域、深度）；零 token 内置规则提取为降级通道 |
| 2 关注主题（选主题） | 勾选/调整领域 | `PUT /onboarding/draft` | 提交 `domains` + `discovery_directions`（仅保留已选领域的方向） |
| 3 订阅来源（看来源） | 逐条勾选候选源 | `POST /onboarding/review` | 候选来自内置目录匹配（零 token）；可选 `POST /onboarding/suggest-sources` 做 LLM 增强（origin=ai_recommended） |
| 4 开始接收（确认接收） | 设定关键词/采集时间 | `POST /onboarding/activate` | 提交选中源、高优关键词、排除词、每日采集时间；激活后进入采集调度 |

### D.2 候选来源的生成规则（零 Token 目录匹配）

`catalog.py` 的匹配逻辑（`match_catalog_for_domains`）：

- **精确匹配**：只接受领域 ID / 名称 / 别名的归一化全等（NFKC + casefold）；关键词不作为领域身份，不做模糊猜测。
- **命中目录**：返回该领域预设关键词、排除词与全部内置源；每源默认勾选状态 `selected = (adapter != "tavily_search")`——**Tavily 定向搜索源默认不勾选**（`requires_search_key=true`，需用户自备 Tavily Key，reason 中明示）。
- **未命中目录**：构造 Google 新闻主题 RSS 候选（默认不勾选），并附 `query_disclosure`——「授权采集后，检索词『X』将发送给 Google 新闻」。
- **交错轮询**：多主题候选按轮询交错排序（出版方源排在 Tavily 之前），全局去重；候选池上限 `MAX_SOURCE_CANDIDATES = 30`，并受采集 stage `max_sources` 容量约束（超出的按 `omitted_*` 字段回报）。
- `/catalog/domains` 只暴露分组概要（id、名称、分组、别名、关键词、`source_count`、`public_source_count`、前 2 个公开源标题）。

### D.3 内置目录清单：16 领域 / 39 个内置源

分两组：**通用关注领域 8 个**（`group=general`，纯出版方公开 RSS，无需任何 Key）与**专业领域 8 个**（多数含 1 个 Tavily 定向搜索源）。适配器类型 4 种：`rss`（出版方订阅）、`academic_arxiv`（arXiv API）、`git_releases`（GitHub Releases Atom）、`tavily_search`（Tavily 定向搜索，需 Key，默认不选）。

#### 通用关注领域（8 领域 / 11 源）

| 领域 | 别名 | 内置源（全部 24h RSS） |
| --- | --- | --- |
| 教育与学习 `education_learning` | 教育/学习/教学/教育研究 | MIT News 教育频道；EdSurge |
| 组织、经营与工作 `organization_work` | 管理/经营管理/组织管理/工作/商业管理/人力资源 | MIT Sloan Management Review |
| 产品与设计 `product_design` | 产品/设计/产品设计/用户体验/交互设计 | Nielsen Norman Group；designboom |
| 文化与传播 `culture_communication` | 文化/传播/媒体/新闻传播/文化传播 | The Conversation（全球学者公共写作） |
| 人文与社会 `humanities_society` | 人文/人文社科/社会科学/哲学/历史/社会学 | Aeon |
| 公共事务 `public_affairs` | 公共政策/国际事务/公共事务/国际关系 | 联合国新闻（中文）；联合国新闻（英文） |
| 环境与气候 `environment_climate` | 环境/气候/环境保护/可持续发展 | Carbon Brief |
| 农业与食品 `agriculture_food` | 农业/食品/粮食/农业产业/粮食安全 | 联合国粮农组织 FAO 新闻 |

#### 专业领域（8 领域 / 28 源）

**1. 交换芯片与算力网络 `switch_network`**（5 源）
- 别名：交换芯片技术/交换芯片/算力网络/网络互连/光互连/SerDes/CPO
- 关注词：SerDes, 224G, 448G, CPO, LPO, Tomahawk, UALink, UEC, RoCE, NVLink；排除：游戏显卡/娱乐八卦/股价涨跌/促销活动
- 源：① arXiv cs.AR/cs.NI「switch architecture」论文流（关键词 switch/CPO/interconnect/RDMA/congestion）② OCP 官方邮件列表 RSS ③ The Next Platform ④ Cisco Data Center 博客 ⑤ Tavily「224G 448G SerDes CPO LPO switch ASIC Tomahawk UALink」定向搜索（默认不选）

**2. AI工程与大模型系统 `ai_engineering`**（4 源）
- 别名：AI工程学/AI工程/人工智能/大模型/LLM/Agent/机器学习系统
- 关注词：vLLM, Agent, RAG, Inference, Quantization, KV Cache, Benchmark, MCP, Reasoning, Evaluation；排除：AI绘图美女/Prompt卖课/股票行情/网红带货
- 源：① Hugging Face 工程博客 ② arXiv cs.CL/cs.AI ③ vLLM GitHub Releases（FP8/Speculative/Attention/CUDA/ROCm）④ Tavily「LLM inference vLLM agent architecture benchmark」定向搜索（默认不选）

**3. 芯片半导体与先进封装 `semiconductor`**（3 源）
- 别名：半导体/芯片设计/先进封装/IC设计/HBM/CoWoS/Chiplet
- 关注词：HBM4, CoWoS, Chiplet, UCIe, TSMC, GAA, 2nm, Foundry, Interposer；排除：股市点评/概念股推荐/散户/营销广告
- 源：① EE Times ② ServeTheHome（ASIC/GPU/PCIe/CXL/HBM/NIC）③ Tavily「HBM4 CoWoS UCIe chiplet TSMC GAA packaging」定向搜索（默认不选）

**4. 临床医学与生命科学 `clinical_medicine`**（4 源）
- 别名：医学/临床医学/肿瘤学/生物医药/循证医学/药学/生命科学
- 关注词：Phase III, RCT, OS, PFS, FDA, Guideline, NCCN, Biomarker, Immunotherapy, 循证；排除：养生偏方/保健品招商/神医/医疗广告
- 源：① NEJM 目录订阅（trial/therapy/placebo/survival/diagnosis）② Nature Medicine ③ The Lancet ④ Tavily「clinical trial phase III guideline FDA approval PubMed」定向搜索（默认不选）

**5. 金融研究与宏观投资 `finance_macro`**（3 源）
- 别名：金融/宏观经济/投资研究/二级市场/量化/资产配置
- 关注词：FOMC, Yield Curve, CPI, Liquidity, Credit Spread, Valuation, Capex, ROE；排除：涨停板预测/带单老师/币圈喊单/开户返佣
- 源：① 美联储官方新闻订阅（FOMC/monetary/rate）② BIS 国际清算银行研究公告（48h）③ Tavily「macroeconomic monetary policy credit spread capex earnings」定向搜索（默认不选）

**6. 法律合规与技术政策 `legal_policy`**（3 源）
- 别名：法律/合规/监管政策/AI治理/数据隐私/知识产权
- 关注词：GDPR, EU AI Act, Compliance, Antitrust, Privacy, NIST, Copyright, Audit；排除：法律咨询广告/婚姻纠纷引流/八卦花边
- 源：① NIST Cybersecurity Insights 博客（48h）② EFF 更新订阅（48h）③ Tavily「AI regulation GDPR compliance antitrust privacy legislation」定向搜索（默认不选）

**7. 基础软件与云原生系统 `systems_cloud`**（3 源）
- 别名：基础软件/云原生/分布式系统/数据库/操作系统/内核/后端架构
- 关注词：Kubernetes, Rust, eBPF, Raft, LSM, NVMe, io_uring, OLAP, Latency；排除：培训班招生/面试八股文/软文推广
- 源：① Kubernetes 官方博客 ② Rust 语言 GitHub Releases（48h）③ Tavily「distributed database storage eBPF Linux kernel io_uring」定向搜索（默认不选）

**8. 新能源与具身智能制造 `energy_robotics`**（3 源）
- 别名：新能源/机器人/具身智能/自动驾驶/储能/电池/智能制造
- 关注词：VLA, Sim2Real, Solid-state Battery, BMS, End-to-end, Actuator, LFP, LiDAR；排除：买车优惠/试驾软文/股价涨停/车展八卦
- 源：① arXiv cs.RO 机器人论文流 ② IEEE Spectrum 机器人与工业 ③ Tavily「具身智能/固态电池/自动驾驶」定向搜索（默认不选）

### D.4 学术/专业研究源缺口清单与计数口径（2026-12-03 复盘）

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

**验收口径**：每接入一个学术源，D.3/D.4 同步更新「学术目录层」计数；目标先把「4 站点 6 条」提升到「每专业领域至少 1 条课题级可检索源 + 2 条期刊/会议目录」。

### D.5 增补一个行业/知识源的操作要点

1. 编辑 `backend/mica/knowledge/catalog.py`：通用领域加进 `GENERAL_CATALOG`（字段：id/name/aliases/group/group_label/description/keywords/exclude_keywords/sources）；专业领域加进 `DOMAIN_CATALOG`（启动时自动 `GENERAL_CATALOG + DOMAIN_CATALOG` 合并）。
2. 源字段必填：`title / url / adapter / interval_hours / reason`；`tavily_search` 源默认不勾选并在 reason 中声明需要 Key。
3. 领域匹配是全等匹配：新领域记得在 `aliases` 里补齐用户可能输入的口语说法。
4. 若该领域候选源总数较多，注意 30 条候选池上限与采集 `max_sources` 容量——超出部分会被截断并回报计数。
