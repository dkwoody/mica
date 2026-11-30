# Mica V4.5 Final · 10-Open-Source-Ecosystem

> 正文分章摘录，原章节编号不变。以 ../Mica_V4.5_Final_Design.md 为唯一实施规范。


## 16. 配置包与开放社区生态

### 16.1 Knowledge Pack 是社区贡献的主要单位

平台应允许专业人士无需编写代码即可贡献知识获取能力。一个配置包可以组合领域、来源、采集策略、提取规则、评价样例，以及可选的**基线种子清单 `baseline_seeds.yaml`（P1）**；来源包和策略也可独立复用。`baseline_seeds.yaml` 仅列出公开权威资料的规范标识（如规范号/版本、DOI、arXiv ID、仓库路径与 tag），**不含任何正文或摘要**，导入后可直接跳过搜索加速 §9.4 基线构建（许可与访问检查照常执行）。包严禁包含个人职业身份、私有知识内容、API key、内部项目、受限论文全文或可执行脚本。

```text
mica-packs/
├── domains/
│   ├── ai-engineering/
│   │   ├── manifest.yaml
│   │   ├── domain.yaml
│   │   ├── bindings.yaml
│   │   ├── queries.yaml
│   │   ├── extraction.schema.json
│   │   ├── quality.yaml
│   │   ├── examples/
│   │   └── README.md
│   ├── switch-asic/
│   └── switch-software/
├── sources/
├── policies/
└── validation/
```

```yaml
id: example.ai-engineering
version: 0.1.0
schema_version: 1
name: AI Engineering
license: CC-BY-4.0  # 示例；实际授权由贡献者声明并核查
maintainers: []
requires:
  adapters: [rss, web, git, academic_arxiv]
permissions:
  network: public_only
  paid_sources: false
contents:
  domain: domain.yaml
  bindings: bindings.yaml
  queries: queries.yaml
  extraction: extraction.schema.json
  quality: quality.yaml
```

来源定义及 URL 本身不意味着可以再分发来源的全文。实际选择代码与配置许可证之前，应确认既有代码及第三方授权。包需有清楚的适用领域、样本、维护状态、兼容版本和来源验证日期；未知或失效来源不被标记为通过。导入时校验 schema、依赖、签名/校验和（发行机制支持时）、安全策略与引用完整性，不执行包内代码。

### 16.2 配置优先级

`内核安全约束 > 用户明确权限/锁定 > 用户自定义覆盖 > 已批准的 AI 提案 > 已安装包默认值`。安全约束不能被配置包覆盖。包升级使用三方 diff（旧包、当前用户覆盖、新包）；保留用户本地调整，存在冲突时等待确认。删除包不自动删除已获得的知识或用户自定义来源。导出时由用户选择公共范围，脱敏扫描后预览。

### 16.3 社区流程

```mermaid
flowchart LR
    A[AI 生成个人配置] --> B[专业用户验证]
    B --> C[脱敏导出配置包]
    C --> D[GitHub PR / 配置检查]
    D --> E[领域维护者审查]
    E --> F[发布可导入版本]
    F --> G[更多用户试用]
    G --> H[失效来源与改进反馈]
    H --> D
```

初期以主仓库或独立 `mica-packs` 仓库 + 静态目录实现，不开发复杂市场。为非程序员提供界面导出包和 Issue 表单。CI 自动验证结构、重复 ID、非法 URL、秘密信息、许可证字段、必要 fixture 与适配器声明；真实网络测试限频，不把短期网络故障直接当作永久失效。维护者按专业领域复核术语与来源质量。第三方社区包不等于官方质量保证。

## 20. 开源交付、文档与增长路径

### 20.1 开源用户采用路径

```mermaid
flowchart LR
    A[公开专业知识示例与演示] --> B[30秒理解价值]
    B --> C[简单安装/无密钥演示]
    C --> D[自己的第一批有用知识]
    D --> E[长期使用与外部工具消费]
    E --> F[贡献来源/配置/测试]
    F --> G[更多可靠领域包]
    G --> A
```

首发优先建立 AI Engineering 示例知识库和对应的高质量技术文章专栏以触达更广泛的开发者；交换芯片与交换机软件示例用来证明技术深度与非论文知识处理能力。示例可采用静态可浏览快照、更新日志和可导入配置包，不依赖用户先部署才能看到价值。公开资料的再分发权限单独核查，示例不得混入企业内部资产。

### 20.2 仓库与安装

建议在现有仓库内逐步归整，避免大规模移动造成不必要兼容问题：

```text
mica/
├── README.md / README.zh-CN.md
├── LICENSE / CONTRIBUTING.md / SECURITY.md
├── compose.yaml / .env.example
├── docs/                  # 快速入门、架构、协议、隐私、FAQ
├── backend/               # 现有 Mica Runtime 与核心模块
├── frontend/              # Web / PWA
├── adapters/              # 可复用采集与输出适配器（逻辑边界）
├── packs/                 # 可选领域、来源、策略包
├── examples/              # 脱敏、合法的演示数据
└── tests/benchmark/        # fixture、回归、评估
```

目标安装示例（尚未验证）：

```bash
git clone <official-mica-repo-url>
cd mica
docker compose up -d
```

发布前替换真实仓库地址、端口及 CI 验证命令。默认启动 Mica 自有轻量库，无外部知识服务；可选连接器由用户配置。提供停止、升级、协调备份恢复及排障。无 GPU 和最低资源要求以实测为准。无密钥离线演示不访问外部网络；公开演示为隔离的合法预编译知识及受控交互，不要求建设 SaaS。

### 20.3 README 与官网首屏标准文案（P06 冻结规范）

![图 18 品牌与开源首屏](../assets/18-brand.png)

首屏优先呈现四项用户价值（主动发现知识 → 持续理解变化 → 辅助专业判断 → 创造专业成果）；Engine、Studio、Knowledge Diff、MCP、证据治理等技术细节置于功能展示、架构与文档章节，不堆叠为主标题。`Stop re-running Deep Research every morning` 作为演示或场景章节钩子。

**英文标准首屏**：
```markdown
# mica

**Your Personal AI Think Tank**

**Make Knowledge Matter.**

Let knowledge find you. Turn knowledge into value.

- Discover what matters — proactively find relevant knowledge.
- Understand what changed — track meaningful changes with evidence.
- Make informed decisions — apply knowledge to your own context.
- Create lasting work — turn knowledge into professional outputs.

Open Source · Self-Hosted · Evidence-Backed

Independent Core · Open Ecosystem
```

**中文标准首屏**：
```markdown
# mica

**你的个人智库**

**让知识真正产生价值。**

让知识主动到来，让知识创造价值。

- 主动发现知识：持续获取值得关注的专业知识。
- 持续理解变化：识别有证据支持的关键知识增量。
- 辅助专业判断：结合个人工作与研究约束使用知识。
- 创造专业成果：将知识转化为工作产物与专业作品。

开源 · 自托管 · 证据支撑

独立内核 · 开放生态
```

> 品牌内涵说明：Mica 与 Make 建立创造、实践与价值转化的品牌联想，Make Knowledge Matter 强调知识服务专业判断与成果创造（此为品牌创意，不宣称 Mica 源自 Make 或二者读音相同；Mica 字面原义仍为云母）。

**README 其余结构顺序**：
1. 45 秒真实运行演示与并列入口「Browse Static Showcase / Quick Start」（同时展示今日知识、今日创作灵感以及不写文章用户的工作产物与 MCP 收益）。
2. 三步安装、无密钥静态样板间、示例知识库与公开配置包。
3. 独立运行、外部只读接入与开放导出，如实列出已认证能力及局限。
4. 架构、隐私（P01 边界）、已知问题、公开 Benchmark 与版本信息。
5. Contribution：领域源、配置包、测试 fixture、代码与渠道模板。

建议开源前确定许可证（例如考虑 Apache-2.0 或 MIT，但此处不替用户决定），核查 Mica、AstraWiki、嵌入服务、依赖、模型及数据许可证与知识产权归属；第三方代码必须保留必要通知。不能把此前企业内部代码和工作产物未经授权开源。设置安全问题私下报告渠道、贡献协议/签署机制（如需要）、清晰维护范围和版本政策。

### 20.4 社区传播与维护

以真实技术文章、开源社区、GitHub、工程师社群及公众号展示“一个领域从零初始化、一次知识变化如何入库、如何被 Coding Agent 复用”，不以泛化 AI 宣传为主。收集首批用户的安装失败和价值反馈，优先解决可复现问题。对公共包贡献设立简单的 PR/Issue 模板、维护者与质量状态。GitHub Star 仅代表关注，不等于活跃使用；使用统计默认通过自愿本地报告、问卷与社区反馈获取。

![图 10 开源生态与知识创作传播闭环](../assets/10-community.png)

用户可以在文章附上 Mica 项目及可复用的公共知识配置包链接；不强制水印、宣传或向平台上传私人作品。

### 20.4b 三大原生可传播机制

![图 25 公开证据附录与分享卡](../assets/25-evidence-appendix.png)

开源传播不靠口号与强制水印，而靠产出物本身的**专业公信力与零安装体验**：

1. **可核验证据附录（Evidence Appendix，P0）**：Studio 每次定稿（`MasterRelease`）时，自动随附生成一份精简「可核验证据附录」Markdown 尾注或独立静态 HTML 证据页（受 §13.3a 分发许可过滤，绝不外泄 `local_only` 约束或未授权全文）。页面列出「核心论断 → 一手规范/论文版本与章节定位 → 核验状态」对照表，并附所用的公开 `Knowledge Pack` 一键导入链接。作者附加它是为了证明专业严谨、提升文章公信力；读者点击即可见 Mica 底层能力。
2. **Knowledge Diff 与方案对比公开分享卡（P0，P01 边界）**：在 Knowledge Diff 卡片与方案对比矩阵（Decision Matrix）支持基于可公开分发的证据与公开上下文**独立生成**「公开分享卡」（高清长图或 Markdown 摘要），经现有预检与人工授权后导出。**单纯删除 `local_only` 字段、名称或数值不构成安全脱敏**；混合私有上下文且无法确认安全的推演结果不允许直接外发，仅保留内部定稿与授权本地文件输出。
3. **免部署静态智库样板间（P0）**：面向公开演示领域（AI 工程、交换芯片、交换机软件），从真实跑通的个人智库定时导出纯静态只读站（可托管于 GitHub Pages），让访客无需安装 Docker 或填 API Key 即可在 30 秒内浏览真实的领域现状页、版本 Diff、证据抽屉与方案对比。

### 20.4a 45 秒开源演示与首次价值交付

| 时间段 | 真实演示内容 |
|---|---|
| 0–5 秒 | 多标签页查资料 vs Today 的少量有效增量，数字采用实际测试回执 |
| 5–15 秒 | 一句话定义需求；真实来源候选、试采验证、渐进可用 |
| 15–28 秒 | Knowledge Diff 与原文定位；展示实际门禁拦截案例 |
| 28–38 秒 | 同一知识供 Coding Agent（MCP）与 Studio（专业母稿）使用 |
| 38–45 秒 | 展示 Markdown/经认证的 OKF 输出或 Obsidian 阅读、公开演示与自托管入口；明确预计算及加速 |

免 Key 公开演示可用静态合法样本及受控交互，不要求先建完整多租户云服务。所有录屏明确真实或演示状态，不虚构性能数字。首次人工配置目标 ≤3 分钟；首条有效知识到达时间按真实领域分别记录。

### 20.5 保留商业化空间但不增加当前复杂度

完整自托管核心不人为阉割，知识导出和 MCP 不设付费锁。未来可选托管服务、团队共享、专业知识服务与 Agent API 的前提是存在真实需求、明确许可及可持续成本。当前不设计计费、租户系统或大型市场，避免商业假设阻塞开源采用。
