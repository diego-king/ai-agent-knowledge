# AI Agent YouTube 精品短课索引（按 Topic 分类）

> **范围**：面向有软件工程基础、但刚开始系统学习 AI Agent 的学习者；优先 **General-purpose AI Agent Engineering** 的短视频，而非 Voice / Vision / Multimodal 专项。与仅收录大学课程的 `docs/university-ai-agent-courses.md` 严格分离。
>
> **更新日期** 2026-12-18 · **版本** v1.22 · **状态** 强化内容去重与增量学习价值准入条件；保留原有 14 个 Topic、38 节（新增 0、删除 0），未重新核验或评分。v1.21（2026-12-17）强化通用性、长期价值与原理优先；v1.20（2026-12-15）重组 Topic；v1.19（2026-12-12）新增 1 节 Loop Engineering 短课。
>
> **唯一维护路径**：`diego-king/ai-agent-knowledge` / `main` / `docs/youtube-ai-agent-courses.md`。每次提交前读取最新全文与 blob SHA，原路径合并，不创建副本。

## 1. 新手优先：选课标准（每次人工或自动更新必须执行）

### 1.1 学习目标、优先级

- **学习路径**：Beginner → General AI Agent Engineer → Production-ready Agent Systems。已有编程背景，但 AI Agent 知识从基础开始；按知识依赖推荐，不要求每个 Playlist 全看。
- **核心必修**：RAG 基础 / Retrieval / Agentic RAG、Agent Fundamentals、LLM / Agent / Workflow 区别、ReAct / Agent Loop、Tool / Function Calling、MCP、Context Engineering、Session / State / Memory、Design Patterns、Multi-Agent、Agent Evaluation / Reliability / Safety。
- **逐步补充**：RAG Chunking / Reranking / Evaluation、Router / Worker、Event-driven / Long-running Agent、Persistence / Retry、Human-in-the-loop、Tracing / Observability、Production Engineering。
- **最高优先级：通用性（Vendor-neutral）、长期价值（Evergreen）、原理与概念（Principles-first）**。以跨模型、跨框架、跨云平台可复用的 AI Agent Engineering 知识为主，不以学习某家公司的产品为目标。筛选时问：换成其他框架/模型/云平台后是否仍能应用？未来 2–3 年技术栈升级后核心知识是否仍有价值（判断目标而非时效保证）？是否解释 What、Why、How it works、When to use、Trade-offs 和 Failure Modes，而非只教操作步骤？
- **新增准入条件**：必须以通用原理、架构、设计模式、概念对比或工程权衡为主体。厂商官方频道（Google、AWS、Microsoft、OpenAI、Anthropic、IBM、LangChain 等）仍是合格来源，但频道权威不等于内容通用。允许用具体产品/SDK作为辅助例子，前提是脱离该产品仍可独立理解并迁移；若主要讲特定平台、专有产品功能、API/SDK 调用、控制台配置、版本更新或部署跟练，则不新增，B 级也不例外。
- **优先顺序**：跨平台概念课 > 原理为主、厂商实现为辅的课程 > 不收录平台实操为主的教程。主题相同优先更通用、更耐久、更深入解释原理的课程，而不是更新或更知名的视频。不得为了每月数量降低准入条件。
- **避免重复内容（Non-redundancy，硬性准入）**：在通用性、长期价值、原理优先之外，每条新增课程必须能补齐一个尚未覆盖的知识点，或显著加深已有知识点的理解。不得仅因频道、讲师、标题、案例、框架或发布日期不同而重复推荐同一内容。先按 §1.4 证明增量学习价值，再评分；没有明确增量就不新增，即使课程本身很优秀。
- **暂缓专项**：Voice AI、Vision AI、Gemini Live、音视频流处理、实时多模态、单一产品使用演示、营销宣传及纯 Coding Demo。只有具备明确跨场景价值（例如通用 SQL / Vector / Memory Bank 架构）的专项视频才可作为 **B 补充** 收录，不进入通用新手主线。

### 1.2 时长与教学形式

- **硬性标准 ≤ 20:00**，优先能完整解释一个问题的 5–15 分钟短课。
- **超过 20:00 的视频全部排除**，不因质量高、频道权威或 B 级补充身份而破例。
- **最长 20:00**。未核实准确时长的候选继续标记 `Needs Review`；确认超过 20:00 时须从本 Markdown 的推荐/候选课程列表移除。
- 以原理解释、架构图、设计权衡、概念对比为主；可以少量代码辅助，但不收以 IDE 跟练、逐行 Coding 为主体的视频。
- 不因出自官方频道或属于某个播放列表就自动全收；**逐个视频独立评分**。

### 1.3 硬性核验与评分

**正式标记 `Current` / `Evergreen` 前必须确认**：直接 YouTube 视频 URL / Video ID、真实频道、可访问性、发布日期、准确时长、内容与标题及收录主题相符；框架 / API 内容还需对照当前官方文档。证据不足保留在候选表并标记 `Needs Review`，不能宣称已核验。

| 评分维度 | 权重 | 判断原则 |
|---|---:|---|
| 新手适用性与通用 Agent 相关性 | **30** | 基础性、跨框架/模型/云平台可迁移性；平台依赖强者不通过新增准入 |
| 技术准确性与时效 | **25** | 原理正确、长期有效、低版本依赖；协议与辅助实现仍核对官方文档；不因发布时间新而加分 |
| 讲解清晰度 | **20** | 清晰解释 What / Why / How / When、架构、设计权衡与失败模式；不奖励操作演示 |
| 课程结构与系统性 | **15** | 知识衔接、独立完整、明确的增量知识价值与现有课程互补；高度重复直接不准入 |
| 时长与信息密度 | **10** | 只收录 ≤20:00；优先 5–15 分钟 |
| **合计** | **100** | **A ≥85（主线优先）**；**B 75–84（补充）**；**C <75（暂缓/排除）** |

先执行 §1.1 的通用性、长期价值、原理优先准入条件及 §1.4 的内容去重，再评分；不符合条件的候选不得凭高分收录。A 级主线须以通用原理为主；B 级补充仍须具备独立、长期、可迁移的概念价值。原有条目与翻译历史先保留，后续例行复核逐步识别平台依赖、寻找更通用替代；未复核不得直接改分或归档。

评分是编辑判断，非 YouTube 官方评分。初筛 A/B 是依据主题的**推荐级别**，不是未经复核的视频真实性评分；只有核验完毕才能给出完整分项数值。

### 1.4 双层去重与增量学习价值（每次搜索、推荐及更新必做）

1. **硬去重：Video ID**。规范化 youtu.be / watch / share / 参数链接，提取 11 字符 YouTube Video ID；全文扫描所有 Topic、交叉引用、历史条目和归档，同一 ID 不得再次新增。保留 HeyGen 翻译记录，避免重复翻译。
2. **语义去重：知识点而非视频数量**。先阅读完整现有课程索引，再比较候选与所有相关 Topic、历史条目及本次其他候选（包括不同频道）的核心学习目标、关键机制、概念覆盖、讲解深度和设计权衡。优先根据视频实际内容、章节、字幕/文字稿或可信课程说明判断；不得只看标题或缩略图。证据不足以判断是否重复时标记待核，不进入正式推荐。
3. **增量准入（必须在评分前通过）**：每个候选须明确回答“看完已有课程后，再看这节课能多学到什么？”仅换厂商、Framework、讲师、案例或表达方式重讲相同核心概念，或只增加产品操作细节，不算新增知识。若已被一节或多节现有课程充分覆盖，则排除，而不是降为 B 级补充。可容许少量必要基础回顾，但新增机制、设计权衡、适用边界、失败模式或独立进阶知识必须是实质性学习目标。
4. **按重叠程度处置**：
   - **基本相同 / 高度重叠**：不新增、不重复推荐。若候选经核验明显更通用、更准确、讲得更透彻或更高效，则作为旧课的替代方案而非额外必看课程；按归档规则保留旧条目历史与翻译记录。
   - **部分重叠但具有明确增量**：仅当独立知识点值得单独学习且满足其他准入条件时纳入；注明与哪节已有课重叠、哪些内容可跳过、独立学习价值是什么。必要时列为 B 级选修，而非重复的必修内容。
   - **知识缺口 / 独立学习目标**：优先推荐，例如已有 RAG 基础后补齐 Metadata Filtering、Hybrid Search、Reranking 或 Retrieval Evaluation，而不是重复另一节 RAG 101；已有 Agent Loop 课后补齐独立的终止条件、错误恢复或验证机制，而非仅换框架重讲 Loop。
5. **一个核心知识点优先一个最佳主课**。主题相同优先保留最通用、长期有效、原理讲解清晰且准确的课程，其后比较时长；发布时间新旧仅用于技术时效核验。一个视频只挂一个主 Topic，其他 Topic 只交叉引用；不同播放列表和频道不能绕过去重。
6. **推荐时同时给出去重依据**：候选列出对照的已有课程（标题或 Video ID）、重叠知识点、独有新增知识点、处置（新增 / 替代 / 不推荐 / 待核）及理由。新课独立价值不能明确说明时，不收录；无重叠也应说明补齐的知识缺口。综合评分不能抵消重复内容。
7. **每月添加节制**：优先新增最多 **5 节真正高价值、非重复** 精品短课；没有符合条件的课程就写“本月无新增”，不得为了数量凑课程或重收旧课。现有条目与翻译记录暂不批量删除；后续根据实际内容逐步复核，优先维护互补而非重复的学习路线。

### 1.5 视频元信息和维护

每个条目至少保存英文标题、完整直达 URL、时长、**YouTube 原视频发布日期**、**发布频道 / Publisher**、**实际主讲人 / Presenter（未核实则标“待核实”）**、系列、中文知识点、推荐级别、主 Topic、时效状态。发布日期、细分评分、实际播放时长如果无法核准，必须标明待核实，**不得填猜测**。

| 内容类型 | 深度复核建议 | 主要风险 |
|---|---|---|
| Agent Fundamentals、ReAct、RAG 原理 | 每 6 个月 | 核心概念明显错误 |
| Architecture、MCP、Context / Memory、Multi-Agent | 每 3 个月 | 协议或最佳实践实质变化 |
| ADK、Agents SDK、LangGraph、Cloud API、具体代码 | **每月扫描时** 与官方文档对照 | SDK / API 过时、示例无法复现 |
| 视频可用性和明显过时信号 | **每月扫描时** | 私有化、删除、内容失配 |

状态：`Current`、`Evergreen`、`Needs Review`、`Outdated`、`Unavailable`。经典原理不因发布时间较早而自动归档；确实过时的课程注明原因并移至文末归档，保留可追溯记录。

### 1.6 YouTube 发布日期与过时筛选（必执行）

- **每个视频仅展示一个日期字段：`YouTube 发布日期（Published Date）`**，采用 YYYY-MM-DD；该日期是视频在 YouTube 的原始发布日，而不是 Markdown 更新日、B站转载日、内容修改日或技术审核日。优先采用 YouTube 视频搜索/官方页面公布的日期，其他来源只作为交叉核对。无法确证时写 `待核`，不得猜测。
- 每次新增课程都要核实发布日期和 11 位 YouTube Video ID。现有条目只做**按发布年月与技术变化的过时风险筛查**，不再为视频记录或展示内容更新日/最后技术审核日。
- **不是按年龄自动删除**：通用 Agent / ReAct / RAG 基础知识可能长期有效；涉及 MCP 版本、ADK、LangGraph、SDK、Cloud API 或实操配置的旧视频，优先和现行官方文档对照。
- 继续沿用第 1.5 节的复核频率：基础概念每 6 个月、Architecture/MCP/Memory/Multi-Agent 每 3 个月、具体 SDK/API 每月。发布超 12 个月的 MCP/架构视频及超 6 个月的框架/API 实操进入优先筛查，但不能仅凭视频年龄宣布过时。
- 证实技术错误、API 已不兼容、视频失效或有显著更好的重复替代课程时，将条目从当前 Topic 主推荐移到归档，记录 YouTube ID、**原始发布日期**、具体过时原因、替代课程（可用时），并永久保留 HeyGen 已翻译 ID 去重记录。
- 每月报告新增、过时、归档和替代数量；对内容是否准确的判断可以写在维护报告或状态说明，但**不新增任何视频日期列**。

## 2. 按 Topic 的 38 节短课索引

**原始 21 节的历史统计**：AI Agent Crash Course 11、Modern AI Agents 6、The Agent Factory 3、The Omni App 1；其中 18 节 ≤20 分钟，3 节 >20 分钟。**这 3 节超时视频已从当前 Markdown 视频列表及推荐引用移除**。此前另新增 **4 节候选（RAG 2 + Graph 2）**；此前手动扩充 **8 节 RAG 候选**，按 ≤20 分钟硬标准去除 3 节超时视频后，加上 1 节新核对的 Loop Engineering 短课后，共 **31 节**，其中 RAG 主题共 10 节；精确时长未确认时保持待核，不计入原始 21 节统计。本次专题人工补录不改变每月例行更新优先最多 5 节的规则。**此前 31 节按所记载时长均 ≤20:00。** 近似时长仍需官方核验，若实测超时即移除。该批仍为候选，**元数据状态为 `Needs Review`（最后候选整理 2026-11-07）**；部分视频链接和时长已交叉核对，但并非全部完成 YouTube 官方页面/发布日期核验，不应错误展示为正式“已验证”。

**发布日期说明**：仅记录各视频的 YouTube 原始发布日期。已根据 YouTube 搜索中的视频资料和按原视频 ID 的交叉核对整理原 30 个保留视频日期；新增 Loop 工程视频的 YouTube 日期另记于视频条目；此更新仅代表发布日期核验，不代表已对该批候选的技术内容完成全面审核。

**A / B** 表示学习优先级。已核验条目的分项评分见各条目的说明。YouTube 链接为**单视频直达链接**，不以搜索结果 URL 冒充已确定的视频 ID。

**Topic 导航（按知识体系）**：

| 学习阶段 | Topic | 主条目数 |
|---|---|---:|
| 基础与执行 | [2.1 AI Agent Fundamentals｜基础](#topic-fundamentals) | 1 |
| 基础与执行 | [2.2 Agent Architecture & Design Patterns｜架构与设计模式](#topic-architecture) | 4 |
| 基础与执行 | [2.2A Agent Loop & Harness Engineering｜循环与 Harness 工程](#topic-harness) | 2 |
| 基础与执行 | [2.2B Graph Engineering & Workflow Orchestration｜图与工作流编排](#topic-graph) | 2 |
| 能力与知识 | [2.3 Tool Calling & MCP｜工具调用与协议](#topic-tools) | 5 |
| 能力与知识 | [2.4 Context Engineering｜上下文工程](#topic-context) | 1 |
| 能力与知识 | [2.4A Session / State / Memory｜会话、状态与记忆](#topic-memory) | 4 |
| 能力与知识 | [2.4B Agent Skills & Plugins｜技能与插件](#topic-skills) | 1 |
| 系统设计 | [2.5 Multi-Agent Systems｜多智能体](#topic-multi) | 2 |
| 系统设计 | [2.6 RAG & Agentic RAG｜检索增强生成](#topic-rag) | 10 |
| 生产与进阶 | [2.7 Agent Evaluation & Observability｜评估与可观测性](#topic-eval) | 2 |
| 生产与进阶 | [2.7A Agent Safety & Security｜安全与权限](#topic-safety) | 1 |
| 生产与进阶 | [2.8 Production Reliability, Runtime & Deployment｜生产可靠性与部署](#topic-production) | 3 |
| 生产与进阶 | [2.9 Self-Improving Agents / RSI｜自我改进智能体](#topic-rsi) | 0（待补齐） |
| **合计** | **14 个 Topic** | **38** |

每个视频保留一个主 Topic；其他 Topic 通过链接交叉引用。本次仅强化选课及内容去重规则，原有课程分类、推荐级别和元数据未重新核验。

<a id="21-ai-agent-fundamentals"></a>
<a id="topic-fundamentals"></a>
### 2.1 AI Agent Fundamentals｜基础

学习 LLM、Agent、Workflow、ReAct 的边界。设计模式见 §2.2。

| 级别 | 视频（YouTube 直达） | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A** | [AI agents explained: Build your first agent in 8 minutes](https://www.youtube.com/watch?v=Zqno_vux6d8) | 8:29 |2026-06-10| Modern AI Agents | **Google Cloud Tech** | Smitha Kolan | LLM vs Agent、ReAct、Planning、简单 Agent 构建；后半段 ADK 实操可选看 |

<a id="22-agent-architecture"></a>
<a id="topic-architecture"></a>
### 2.2 Agent Architecture & Design Patterns｜架构与设计模式

学习 Single / Sequential / Parallel、Router / Coordinator、Agent-as-Tool 和架构选型；Loop 与 Graph 专项见 §2.2A、§2.2B。

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A** | [AI agent design patterns](https://www.youtube.com/watch?v=GDm_uH6VxPY) | 8:21 |2026-02-27| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | Single / Sequential / Parallel、Workflow vs Agent |
| **A** | [3 Advanced AI agent design patterns](https://www.youtube.com/watch?v=89KKm_a4M7A) | 8:00 |2026-03-17| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | Loop、Coordinator / Router、Agent-as-Tool |
| **A** | [3 ways to design your agentic system](https://www.youtube.com/watch?v=czosBPhFnDI) | 9:05 |2026-11-05| AI Builder Essentials | **Google Cloud Tech** | Annie Wang | 用同一客服案例比较 Single Agent、Agent Team 和 Graph Workflow 的选型条件，说明如何在流程中组合 Agent 与确定性代码。适合用作架构入门第一节。 |
| **A** | [Workflow agents and communication in ADK](https://www.youtube.com/watch?v=WfJcCeLZD2I) | 4:53 |2025-10-08| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | Sequential / Parallel / Loop、Shared Session State、Delegation、Agent-as-Tool |

**架构选型课**为 `Current`，综合评分 **90/100**（新手与通用性 28/30、准确与时效 23/25、清晰度 18/20、结构 12/15、时长与信息密度 9/10）。与 本节的 AI agent design patterns、§2.2B 的 Graph Engineering 101 有部分重叠，本节集中说明何时选用哪种架构，以及怎样组合分工和流程控制。技术内容已对照现行官方文档。 [Google Cloud 架构选型指南](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) · [ADK Workflows](https://adk.dev/workflows/)

<a id="22a-loop--graph-engineeringarchitecture-子主题"></a>
<a id="topic-harness"></a>
### 2.2A Agent Loop & Harness Engineering｜循环与 Harness 工程

Agent Loop 负责迭代决策与工具调用；Harness 围绕模型组织执行、上下文、状态、约束和检查。相关基础见 §2.2 的 Loop Patterns 和 Workflow ADK；Graph 专项见 [§2.2B](#topic-graph)。

**Loop 设计课**综合评分 **93/100**（新手与通用性 27/30、准确与时效 24/25、清晰度 19/20、结构 13/15、时长与信息密度 10/10）。建议先看这节课，1:31 起介绍 Agent Harness 的四层设计。再看下方的故障排查课，学习识别无限循环、成本失控和自评偏差。技术依据见 [Google Cloud 的 Agent Harness 教程](https://codelabs.developers.google.com/agent-harness-developer-plugin)。

| 级别 | 视频 | 时长 |发布日期| 来源 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 | 元数据状态 |
|---|---|---:|---|---|---|---|---|---|
| **A · Loop 设计** | [What is loop engineering? A Google engineer explains](https://www.youtube.com/watch?v=RsltNNz4Fzk) | **6:51** | 2026-12-10 | Google Cloud Show | **Google Cloud Tech** | Logan Hennessy | 用 Coding Agent 说明如何设计可靠的 Agent Loop。四层分别负责管理上下文、用确定性规则检查结果、独立审查任务是否完成，以及用基准测试和执行轨迹评估改动。 | Current |
| **A** | [4 ways loop engineering fails (and how to fix them)](https://www.youtube.com/watch?v=ruNekO9De8E) | **4:38** |2026-08-25| Google Cloud Tech | **Google Cloud Tech** | Tilde Thurium、Annie Wang | Loop 失败模式、无限循环、Token/Cost 消耗、自我评估偏差、终止条件；偏概念和可靠性 | Needs Review |

<a id="topic-graph"></a>
### 2.2B Graph Engineering & Workflow Orchestration｜图与工作流编排

判断何时采用 Graph Workflow，先看 [§2.2 的架构选型课](#topic-architecture)。比较执行流程图与检索的 Knowledge Graph，可看 [§2.6 的 GraphRAG 选型课](#topic-rag)。Graph 定义 Nodes、Edges、Router、Fan-out / Join 等显式流程。

| 级别 | 视频 | 时长 |发布日期| 来源 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 | 元数据状态 |
|---|---|---:|---|---|---|---|---|---|
| **A** | [Graph Engineering 101](https://www.youtube.com/watch?v=IrW0_f-w4kA) | **5:56** |2026-09-03| Google Cloud Tech | **Google Cloud Tech** | Tilde Thurium、Annie Wang | Graph vs Loop、Fan-out、Join、Router | Needs Review |
| **B** | [Graph Engineering with ADK](https://www.youtube.com/watch?v=Mzr7byMFy_4) | **6:10** |2026-09-10| Google Cloud Tech | **Google Cloud Tech** | 待核实 | Node、Parallel、Join、Deterministic / LLM Router | Needs Review |

<a id="23-tool-calling--mcp"></a>
<a id="topic-tools"></a>
### 2.3 Tool Calling & MCP｜工具调用与协议

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A** | [How Model Context Protocol (MCP) actually works](https://www.youtube.com/watch?v=cGuyrANVi4A) | 7:58 |2026-06-24| Modern AI Agents | **Google Cloud Tech** | Smitha Kolan | MCP Client / Server / Tools、协议价值 |
| **A** | [MCP vs API: Why traditional APIs are failing AI agents](https://www.youtube.com/watch?v=185XGEMefgc) | 12:25 |2026-07-01| Modern AI Agents | **Google Cloud Tech** | Smitha Kolan | MCP 与 API 的职责比较；注意：**MCP 并不替代 API**，标题较夸张 |
| **B** | [Building your own MCP server with ADK](https://www.youtube.com/watch?v=XwlVHm3JKWU) | 9:02 |2025-11-17| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | MCP Server 及 ADK 示例；先学协议概念 |
| **B** | [Connecting ADK Agents to MCP Servers](https://www.youtube.com/watch?v=JnKkdHaatwU) | 7:39 |2025-11-07| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | MCP Client 连接与 MCPToolset；版本细节需复查 |
| **B** | [How to build an AI Agent and MCP Server (step-by-step)](https://www.youtube.com/watch?v=wBnnA8aIxUs) | 7:54 |2026-06-18| Modern AI Agents | **Google Cloud Tech** | Smitha Kolan | Agent + MCP 实操；**与前两节 MCP 实操部分重叠，二选一即可** |

较早的 ADK MCP 实操课仍可访问。现行 ADK 继续支持 MCPToolset，旧示例的传输参数与 SDK 导入路径需按目标版本核对，保留 `Needs Review`。 [ADK MCP Tools](https://adk.dev/tools-custom/mcp-tools/) · [MCP 2026-07-28 规范说明](https://blog.modelcontextprotocol.io/posts/2026-07-28/)

<a id="24-context-engineering--memory"></a>
<a id="topic-context"></a>
### 2.4 Context Engineering｜上下文工程

关注当前模型调用所需信息的选择、压缩与隔离；跨会话保存见 [Memory](#topic-memory)，按需加载可复用指令见 [Skills](#topic-skills)。

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A** | [Context engineering explained: What every AI developer should know](https://www.youtube.com/watch?v=BBPQYtR7oUk) | 10:05 |2026-07-15| Modern AI Agents | **Google Cloud Tech** | Smitha Kolan | Context Selection、Compression、Isolation；Context vs Prompt Engineering |

<a id="topic-memory"></a>
### 2.4A Session / State / Memory｜会话、状态与记忆

从当前会话状态、持久化恢复到长期语义记忆；与外部知识检索的区别见 [RAG](#topic-rag)。

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A** | [How to add short-term memory to your AI agent (Sessions & State Explained)](https://www.youtube.com/watch?v=vfVcDUCucSs) | 6:03 |2026-03-26| AI Agent Crash Course · **已翻译（zh-CN）** | **Google Cloud Tech** | Annie Wang | Session / Event / State、当前会话记忆 |
| **A** | [How to add persistent memory to your AI agent](https://www.youtube.com/watch?v=HDqzJJhZsxw) | 7:24 |2026-04-08| AI Agent Crash Course · **已翻译（zh-CN）** | **Google Cloud Tech** | Annie Wang | Session Persistence、跨会话恢复；区别于语义记忆 |
| **A** | [AI agent long-term memory with memory bank](https://www.youtube.com/watch?v=KZPo15M2DbM) | 6:44 |2026-04-16| AI Agent Crash Course · **已翻译（zh-CN）** | **Google Cloud Tech** | Annie Wang | Long-term Memory、Memory Bank、Semantic Recall |
| **B** | [AI Agent Memory Architecture: Structured SQL, Semantic Vector Search & Memory Bank](https://www.youtube.com/watch?v=8C4bh59FtsI) | 12:27 |2026-10-28| The Omni App · **已翻译（Mandarin）** | **Google Cloud Tech** | Annie Wang | SQL 精确事实 + Vector 语义检索 + Memory Bank、Async Extraction；Voice 案例，但**架构通用** |

<a id="topic-skills"></a>
### 2.4B Agent Skills & Plugins｜技能与插件

重点学习可复用程序性知识、SKILL.md、Progressive Disclosure、技能组合，以及 Skills / MCP / RAG / Memory 的边界。现有概念对比课一节，专项技能机制与设计模式待后续核验。

| 优先级 | 视频（YouTube 直达） | 时长 |发布日期| 发布频道 Publisher | 主讲人 Presenter | 核心知识点 / 去重说明 | 元数据状态 |
|---|---|---:|---|---|---|---|---|
| **A · 通用概念** | [Skills vs MCP vs RAG vs Memory: What AI Agents Need to Know](https://www.youtube.com/watch?v=X4FVEEegCbk) | 9:11 |2026-09-03| **IBM Technology** | Martin Keen | Skills/可复用流程、MCP/工具接入、RAG/知识检索、Memory/跨会话记忆边界 | Needs Review |

<a id="25-multi-agent-systems"></a>
<a id="topic-multi"></a>
### 2.5 Multi-Agent Systems｜多智能体

比较什么时候拆成 Agent Team，先看 [§2.2 的架构选型课](#topic-architecture)。

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A** | [Foundations of multi-agent systems with ADK](https://www.youtube.com/watch?v=pX0_iIfRilU) | 5:17 |2025-10-01| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | 多 Agent 协作、LLM / Workflow / Custom Agent、Hierarchy |
| **A · 上下文隔离** | [What Are Subagents? Explained in 4 Minutes](https://www.youtube.com/watch?v=AekKS44xBhI) | 3:48 | 2026-11-25 | Deep Agents | **LangChain** | Jess Weng | 主 Agent 把子任务交给独立上下文中的 Subagent，收回简明结果。讲并行、后台执行和何时应保持单 Agent，补充已有的职责分工概念。 |

本轮新增条目状态为 `Current`。**What Are Subagents? Explained in 4 Minutes** 87/100（27/30、23/25、18/20、11/15、8/10）。分项依次为新手及通用性、准确与时效、清晰度、结构、时长密度。 [Deep Agents Subagents](https://docs.langchain.com/oss/python/deepagents/subagents)

<a id="26-rag--agentic-rag"></a>
<a id="topic-rag"></a>
### 2.6 RAG & Agentic RAG｜检索增强生成

RAG 独立覆盖 Retrieval Pipeline、Embeddings、Chunking、Hybrid Search、Reranking、Agentic Retrieval、Grounding、Evaluation。**RAG 不等于 Memory**；此前已翻译的 SQL / Vector / Memory Bank 视频仍只放在 Memory Topic，避免跨 Topic 重复。

**字段定义：Publisher / Channel（视频发布方）与 Presenter（实际主讲人）必须分开。** 例如 IBM Technology 是频道，Marina Danilevsky 是其中一节课的主讲人；没有可信资料时标注“待核实”，不猜人名。**重组前本表 12 个唯一视频 ID**：此前 10 节包括原有 2 节和人工扩充的 8 节，后增加 GraphRAG 选型与运行诊断各 1 节。重组后 10 节留在本 Topic，Skills 概念对比迁至 §2.4B，生产诊断迁至 §2.8。相同知识点沿用“二选一/补充”标识。

#### RAG 基础与 Agentic Retrieval

| 优先级 | 视频（YouTube 直达） | 时长 |发布日期| 发布频道 Publisher | 主讲人 Presenter | 核心知识点 / 去重说明 | 元数据状态 |
|---|---|---:|---|---|---|---|---|
| **A** | [How to use Retrieval Augmented Generation (RAG)](https://www.youtube.com/watch?v=oVtlp72f9NQ) | 6:40 |2024-10-24| **Google Cloud Tech** | 待核实 | 基础 RAG 数据流、Retrieval + Generation；与 IBM RAG 入门二选一；原有条目 | Needs Review |
| **B · 入门替代** | [What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=T-D1OfcDW1M) | 6:36 |2023-08-23| **IBM Technology** | Marina Danilevsky | 基础 RAG、检索/增强/生成、Grounded Answers；和 Google 入门视频二选一 | Needs Review |
| **A** | [What is Agentic RAG?](https://www.youtube.com/watch?v=0z9_MhcYvcY) | 5:42 |2024-10-28| **IBM Technology** | 待核实 | Agent 主动决定何时检索；原有条目 | Needs Review |
| **B · 延伸** | [RAG's Evolution: From Simple Retrieval to Agentic AI](https://www.youtube.com/watch?v=JB2P5Gk23VI) | 8:48 |2026-05-05| **IBM Technology** | Sam Anthony | Keyword → Semantic → Hybrid → Agentic Retrieval；与 Agentic RAG 入门略有重叠，但突出检索演进 | Needs Review |
| **B · 替代** | [RAG vs Agentic AI: How LLMs Connect Data for Smarter AI](https://www.youtube.com/watch?v=fB2JQXEH_94) | 10:01 |2025-12-08| **IBM Technology** | 待核实 | RAG 与 Agentic AI 分工；与 What is Agentic RAG 部分重复，二选一 | Needs Review |

#### Retrieval Architecture & Advanced Strategies

| 优先级 | 视频（YouTube 直达） | 时长 |发布日期| 发布频道 Publisher | 主讲人 Presenter | 核心知识点 / 去重说明 | 元数据状态 |
|---|---|---:|---|---|---|---|---|
| **A · 架构** | [Are Vector Databases Still Needed? RAG, AI Agents & Search](https://www.youtube.com/watch?v=rXFV1ivDe6c) | 10:01 |2026-11-05| **IBM Technology** | Martin Keen | Vector DB vs SQL Index vs Keyword Search vs Long Context：选择与权衡 | Needs Review |
| **B · 进阶** | [Every RAG Strategy Explained in 13 Minutes (No Fluff)](https://www.youtube.com/watch?v=tLMViADvSNE) | 12:51 |2025-11-02| **Cole Medin** | Cole Medin | Chunking、Reranking、Multi-Query、Contextual / Hierarchical / Agentic RAG；基础学完再看 | Needs Review |
| **B · 进阶** | [What Is Chunkless RAG? How Docling & AI Agents Navigate Documents](https://www.youtube.com/watch?v=vRZNJWw78BQ) | 7:00 |2026-08-09| **IBM Technology** | 待核实 | Document Structure / Tree Navigation、Docling；补充替代传统 Chunking 的方法 | Needs Review |
| **B · 实操** | [RAG Reranking Explained: How To Improve RAG Results](https://www.youtube.com/watch?v=R5MPqm0V6aQ) | 14:25 |2025-10-06| **pixegami** | pixegami（频道作者；个人姓名待核） | Reranker、Cohere API、Cross-Encoder、Latency/成本权衡；代码偏多，选学 | Needs Review |
| **A · GraphRAG** | [Why everyone is talking about graphs in AI (and when to skip them)](https://www.youtube.com/watch?v=2sS9XS-Fw90) | 10:22 | 2026-11-19 | **Google Cloud Tech** | Annie Wang | 4:48 起用客服退款案例说明何时采用关系遍历、何时向量检索够用。前半段的 Workflow Graph 与 §2.2 架构选型及 §2.2B 图工程基础有重叠。 | Current |

Google Cloud 课程所属系列为 AI Builder Essentials，IBM 课程来自 IBM Technology。**GraphRAG** 91/100（27/30、24/25、18/20、13/15、9/10）。**生产诊断** 88/100（26/30、24/25、18/20、12/15、8/10）。分项依次为新手及通用性、准确与时效、清晰度、结构、时长密度。 [Google BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) · [ADK Graph Workflows](https://adk.dev/graphs/)

**建议学习顺序**：① Google Cloud Tech 或 IBM RAG Fundamentals（二选一）→ ② IBM Agentic RAG → ③ IBM Vector DB 选型 → ④ [§2.4B 的 IBM Skills / MCP / RAG / Memory 区分](#topic-skills) → ⑤ Cole Medin 的 RAG Strategies → ⑥ 按需学 Chunkless 与 Reranking 实操。IBM 的 RAG Evolution 与 RAG vs Agentic AI 作为可替代补充课，不必全部观看。

**作者与元数据来源（2026-11-07）**：
- IBM 官方 [RAG’s Evolution 页面](https://mediacenter.ibm.com/media/RAGs%2BEvolution%3A%2BFrom%2BSimple%2BRetrieval%2Bto%2BAgentic%2BAI/1_jl9mb1q2) 注明 **Sam Anthony**；IBM RAG Fundamentals 的视频讲解者为 **Marina Danilevsky**。
- [Cole Medin 自维护课程笔记](https://github.com/coleam00/cole-medin-knowledge-base/blob/main/sources/every-rag-strategy-explained-in-13-minutes-no-fluff.md) 给出视频 ID、12:52 和课程知识点。本索引时长按 YouTube 元数据记录为 12:51。
- [IBM Vector Database 视频索引](https://chooseto.ai/watch/rXFV1ivDe6c) 注明 **Martin Keen**、2026-11-05；[pixegami 课程索引](https://www.classcentral.com/course/youtube-rag-reranking-explained-how-to-improve-rag-results-488821) 给出约 14 分钟与 Python 实操大纲。其余无法确认具体出镜人的条目标“待核实”。
- 此前以官方与第三方证据交叉核对。此次已复核 YouTube 时长和可访问性，旧条目按技术和主讲人核验进度保留 `Needs Review`。

**后续补齐**：RAG Retrieval Evaluation（Recall@K / MRR、Groundedness / Faithfulness）、Hybrid Search / BM25、索引时效、访问控制与 Citation Accuracy；新增课程优先选择不超过 20 分钟、以概念教学为主并有独立学习目标的视频。

交叉学习：[生产诊断 / RAG + Observability](#topic-production)。

<a id="27-agent-evaluation--safety"></a>
<a id="topic-eval"></a>
### 2.7 Agent Evaluation & Observability｜评估与可观测性

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A** | [The agent evaluation revolution](https://www.youtube.com/watch?v=WZZLtwnZ4w0) | 8:32 |2025-12-03| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | Agent 全过程/工具/状态评估，不只评价最终回答 |
| **A** | [How to evaluate agents in practice](https://www.youtube.com/watch?v=vuBvf7ZRKTA) | 10:54 |2025-12-12| AI Agent Crash Course | **Google Cloud Tech** | Annie Wang | Component / Trajectory / Human Evaluation |

**后续优先补齐**：Tracing、LLM-as-Judge、评估数据集、回归测试及线上评估。生产诊断案例见 [§2.8](#topic-production)；安全专项见 [§2.7A](#topic-safety)。

<a id="topic-safety"></a>
### 2.7A Agent Safety & Security｜安全与权限

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A · 安全** | [Why AI Agents Need Sandboxes for Security & Access Control](https://www.youtube.com/watch?v=iR4Cy-RURbo) | 6:19 | 2026-11-29 | IBM Technology | **IBM Technology** | Legare Kerrison | Sandbox、默认拒绝、凭据隔离、运行时策略与 Supervisor。适合作为 Prompt Injection 和 Tool Permissions 的防护入门。 |

本轮新增条目状态为 `Current`。**Why AI Agents Need Sandboxes for Security & Access Control** 94/100（29/30、24/25、19/20、13/15、9/10）。分项依次为新手及通用性、准确与时效、清晰度、结构、时长密度。 [IBM Agent Security](https://www.ibm.com/think/tutorials/ai-agent-security)

**后续优先补齐**：Prompt Injection、Tool Permissions、Guardrails。安全内容不能只看一个 Evaluation 视频就视为完整覆盖。

<a id="28-agent-frameworks--deployment"></a>
<a id="topic-production"></a>
### 2.8 Production Reliability, Runtime & Deployment｜生产可靠性与部署

先学框架无关的 Runtime、Checkpoint、Retry、故障诊断和部署边界。旧有云端实操课暂保留待复核；未来新增不收以特定平台部署为主的课程。

| 级别 | 视频 | 时长* |发布日期| 系列 | 发布频道 Publisher | 主讲人 Presenter | 中文核心知识点 |
|---|---|---:|---|---|---|---|---|
| **A · 生产架构** | [AI Agent Architecture: Where Does Your Agent Actually Run?](https://www.youtube.com/watch?v=_iTbNy5aOR0) | 7:01 | 2026-11-26 | IBM Technology | **IBM Technology** | Legare Kerrison | 把推理、Agent Loop、工具执行和持久状态拆成四类工作负载，说明独立扩缩、凭据隔离和 Checkpoint 恢复的设计理由。 |
| **B** | [How to deploy an AI agent to Cloud Run (step by step)](https://www.youtube.com/watch?v=bjZ2M7ThOBc) | 13:44 |2026-07-08| Modern AI Agents | **Google Cloud Tech** | Smitha Kolan | Deployment Lifecycle、Cloud Run；偏 Google Cloud 特定实现，基础学完再看 |

本轮新增条目状态为 `Current`。**AI Agent Architecture: Where Does Your Agent Actually Run?** 92/100（28/30、24/25、18/20、13/15、9/10）。分项依次为新手及通用性、准确与时效、清晰度、结构、时长密度。 [IBM Agentic AI 架构指南](https://www.ibm.com/think/architectures/patterns/agentic-ai) · [Google Cloud 架构组件](https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components)

#### Production Diagnostics（生产诊断）

| 优先级 | 视频（YouTube 直达） | 时长 |发布日期| 发布频道 Publisher | 主讲人 Presenter | 核心知识点 / 去重说明 | 元数据状态 |
|---|---|---:|---|---|---|---|---|
| **A · 生产诊断** | [Why AI Agents Need RAG + Observability](https://www.youtube.com/watch?v=hvnPWgfmvyI) | 9:04 | 2026-11-12 | **IBM Technology** | Matt Aiken | 把 RAG 取回的文档与实时 Logs、Metrics、Traces 结合，说明 Agent 如何用运行证据诊断问题并让运维人员保留决策权。 | Current |

**生产诊断** 88/100（26/30、24/25、18/20、12/15、8/10）。分项依次为新手及通用性、准确与时效、清晰度、结构、时长密度。 [IBM Observability](https://www.ibm.com/think/insights/ai-agent-observability)

**非 RAG 视频主讲人核验说明（2026-11-07）**：Google Cloud Tech 的 [AI Agent Crash Course](https://www.youtube.com/playlist?list=PLIivdWyY5sqLNeW9MPxldbbevMEJGMWBG) 多集视频说明注明 Annie Wang；[Modern AI Agents](https://www.youtube.com/watch?v=Zqno_vux6d8) 系列由 Smitha Kolan 主讲。[Graph Engineering 101](https://www.youtube.com/watch?v=IrW0_f-w4kA) 标注 Tilde Thurium 和 Annie Wang；[The Omni App Memory Architecture](https://www.youtube.com/watch?v=8C4bh59FtsI) 标注 Annie Wang。**Graph Engineering with ADK** 的个人主讲人未能充分独立核实，保留“待核实”。以上 Publisher / Presenter 为独立字段，**不代表其他元数据已通过全量复核**，故仍维持 `Needs Review`。

\* 时长以 YouTube 官方元数据为准，播放器显示可能相差 1 秒。技术时效仍按第 1 节的课程类别定期复核。

<a id="topic-rsi"></a>
### 2.9 Self-Improving Agents / RSI｜自我改进智能体

**待补齐，暂无独立主条目。** 进阶学习 Agent-level 自我改进：Traces → Evals → 修改 Harness / Prompts / Skills → 回归测试；区分运行时纠错、跨任务持续学习与 Model-level SFT / RL。相关基础先看 [Agent Loop & Harness](#topic-harness)、[Evaluation](#topic-eval)；后续仅收录符合第 1 节标准且具有独立学习目标的短课。

## 2A. HeyGen 中文翻译状态（永久去重记录）

> **翻译状态与课程元数据状态是两个独立字段**：`Needs Review` 表示原视频元数据尚待核验；`Translated` 表示已成功生成 HeyGen 中文配音。以后任何人工或月度自动更新、批量提交 HeyGen 前，必须先按 YouTube Video ID 检查本表及 HeyGen 任务记录，**不得重复翻译已完成视频**。除非用户明确要求重新翻译。

| YouTube Video ID / 原视频 | Translation State | 目标语言 | HeyGen Translation ID | 中文视频 |
|---|---|---|---|---|
| [vfVcDUCucSs](https://www.youtube.com/watch?v=vfVcDUCucSs) · Short-term memory | **Translated** | zh-CN | `eba09409636f49c2aba399a50af60db1-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/eba09409636f49c2aba399a50af60db1-zh_zh-CN/original.mp4) |
| [HDqzJJhZsxw](https://www.youtube.com/watch?v=HDqzJJhZsxw) · Persistent memory | **Translated** | zh-CN | `b5095067e5d88966ff36399a2d599026-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/b5095067e5d88966ff36399a2d599026-zh_zh-CN/original.mp4) |
| [KZPo15M2DbM](https://www.youtube.com/watch?v=KZPo15M2DbM) · Long-term memory bank | **Translated** | zh-CN | `9fa3f46c520142437236c86d3179ef70-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/9fa3f46c520142437236c86d3179ef70-zh_zh-CN/original.mp4) |
| [8C4bh59FtsI](https://www.youtube.com/watch?v=8C4bh59FtsI) · AI Agent Memory Architecture: Structured SQL, Semantic Vector Search & Memory Bank | **Translated** | Mandarin | `ca1aaca42e4b49d18d75abcce9f38da4-zh` | [中文 MP4](https://resource2.heygen.ai/video_translate/ca1aaca42e4b49d18d75abcce9f38da4-zh/original.mp4) |

| [89KKm_a4M7A](https://www.youtube.com/watch?v=89KKm_a4M7A) · 3 Advanced AI agent design patterns | **Translated** | zh-CN | `c3b6daf18df6d50314578036adf52215-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/c3b6daf18df6d50314578036adf52215-zh_zh-CN/original.mp4) |
| [WfJcCeLZD2I](https://www.youtube.com/watch?v=WfJcCeLZD2I) · Workflow agents and communication in ADK | **Translated** | zh-CN | `d67e58b58fae63835b62ffb4e2f796fa-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/d67e58b58fae63835b62ffb4e2f796fa-zh_zh-CN/original.mp4) |
| [ruNekO9De8E](https://www.youtube.com/watch?v=ruNekO9De8E) · 4 ways loop engineering fails (and how to fix them) | **Translated** | zh-CN | `2b53b5beea8673f6779cc6daac558fbf-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/2b53b5beea8673f6779cc6daac558fbf-zh_zh-CN/original.mp4) |
| [IrW0_f-w4kA](https://www.youtube.com/watch?v=IrW0_f-w4kA) · Graph Engineering 101 | **Translated** | zh-CN | `37d9880a8b5762aeb3cb8f70ab51d2f2-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/37d9880a8b5762aeb3cb8f70ab51d2f2-zh_zh-CN/original.mp4) |
| [Mzr7byMFy_4](https://www.youtube.com/watch?v=Mzr7byMFy_4) · Graph Engineering with ADK | **Translated** | zh-CN | `48f7f94fc3904bac32a48952094544f7-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/48f7f94fc3904bac32a48952094544f7-zh_zh-CN/original.mp4) |

**HeyGen Loop & Graph 翻译批次（2026-11-07）**：已获用户对五节课程及讲师声音处理的授权，批量任务 `a6ae822d0f3942d6bac4b18c0f6f23a1`；简体中文（Mandarin Simplified）、`translate_audio_only=true`、`mode=speed`、`disable_music_track=false`、保留视频画面/尝试保留原背景音。5 项均已由 HeyGen 确认为 `completed`，中文 MP4 链接见上表。**Running 不等于 Translated**；须在 HeyGen 返回 `completed` 后才填写中文 MP4 URL；遇失败记录 `Failed` 及错误，不重复发起收费任务。

**HeyGen 新一批翻译（2026-11-08）**：用户已明确授权以下四节视频及讲师声音处理；批次 `fcc3e74c634f4e0fafa03e1e569a632f`，简体中文、`translate_audio_only=true`、`mode=speed`、`disable_music_track=false`；HeyGen 已确认 4 项全部 `completed`，中文 MP4 链接见下表。

| YouTube Video ID / 原视频 | Translation State | 目标语言 | HeyGen Translation ID | 中文视频 |
|---|---|---|---|---|
| [GDm_uH6VxPY](https://www.youtube.com/watch?v=GDm_uH6VxPY) · AI agent design patterns | **Translated** | zh-CN | `40f1d78a41a0e92845bcc99ba95713f1-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/40f1d78a41a0e92845bcc99ba95713f1-zh_zh-CN/original.mp4) |
| [cGuyrANVi4A](https://www.youtube.com/watch?v=cGuyrANVi4A) · How Model Context Protocol (MCP) actually works | **Translated** | zh-CN | `4bec0f474581cc67ebefd12aabe11e80-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/4bec0f474581cc67ebefd12aabe11e80-zh_zh-CN/original.mp4) |
| [BBPQYtR7oUk](https://www.youtube.com/watch?v=BBPQYtR7oUk) · Context engineering explained | **Translated** | zh-CN | `2446576cb57ce4b442af63429fdb7468-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/2446576cb57ce4b442af63429fdb7468-zh_zh-CN/original.mp4) |
| [0z9_MhcYvcY](https://www.youtube.com/watch?v=0z9_MhcYvcY) · What is Agentic RAG? | **Translated** | zh-CN | `fecd26e9f62c93f1e5346394aa4dca91-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/fecd26e9f62c93f1e5346394aa4dca91-zh_zh-CN/original.mp4) |

**手动创建的 Multi-Agent 翻译任务（2026-11-08）**：用户已自行在 HeyGen 创建，任务 ID 已通过 HeyGen 账号核验；当前 `running`，尚无成品 URL。请勿重复提交或计入已完成数量。

| YouTube Video ID / 原视频 | Translation State | 目标语言 | HeyGen Translation ID | 中文视频 |
|---|---|---|---|---|
| [pX0_iIfRilU](https://www.youtube.com/watch?v=pX0_iIfRilU) · Foundations of multi-agent systems with ADK | **Running** | Mandarin | `073463f7b49a42db95a810f4896bc94b-zh` | 待翻译完成 |

**HeyGen MCP & Evaluation 翻译批次（2026-11-08）**：用户已授权处理以下四节视频及讲师音色；提交前已比对 GitHub 主索引与 HeyGen 全部 15 项历史任务，均无已有翻译任务。新批次 `da3c7e46da0545ba8ff60b4672e84faf`，按下表顺序创建；简体中文（Chinese Mandarin Simplified）、`translate_audio_only=true`、`mode=speed`、`disable_music_track=false`。HeyGen 已确认全部 4 项均为 `completed`；中文 MP4 URL 已填写。**请勿重复提交**。

| YouTube Video ID / 原视频 | Translation State | 目标语言 | HeyGen Translation ID | 中文视频 |
|---|---|---|---|---|
| [JnKkdHaatwU](https://www.youtube.com/watch?v=JnKkdHaatwU) · Connecting ADK Agents to MCP Servers | **Translated** | zh-CN | `22c81b3a55bd68b9102c90e892c962fa-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/22c81b3a55bd68b9102c90e892c962fa-zh_zh-CN/original.mp4) |
| [XwlVHm3JKWU](https://www.youtube.com/watch?v=XwlVHm3JKWU) · Building your own MCP server with ADK | **Translated** | zh-CN | `c96c0e0474d7c4fc8dd5115b9630b3df-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/c96c0e0474d7c4fc8dd5115b9630b3df-zh_zh-CN/original.mp4) |
| [WZZLtwnZ4w0](https://www.youtube.com/watch?v=WZZLtwnZ4w0) · The agent evaluation revolution | **Translated** | zh-CN | `a410a62f0e961f5b7f598f8b03b5a1b7-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/a410a62f0e961f5b7f598f8b03b5a1b7-zh_zh-CN/original.mp4) |
| [vuBvf7ZRKTA](https://www.youtube.com/watch?v=vuBvf7ZRKTA) · How to evaluate agents in practice | **Translated** | zh-CN | `b0c94b5f8f250151ceb88f14b50f0575-zh_zh-CN` | [中文 MP4](https://resource2.heygen.ai/video_translate/b0c94b5f8f250151ceb88f14b50f0575-zh_zh-CN/original.mp4) |

**用户确认已翻译的课程**

以下记录仅用于翻译去重，未计入推荐清单。翻译平台、任务 ID 和成品链接均未核实，后续仍按 YouTube Video ID 跳过下表中已翻译的课程。

| YouTube Video ID / 原视频 | 发布频道 | 翻译状态 | 后续处理 |
|---|---|---|---|
| [2C_CefSQEAQ](https://www.youtube.com/watch?v=2C_CefSQEAQ) · AI harness crash course | Google Cloud Tech | 已翻译（用户确认） | 跳过重复翻译 |
| [Zamh36RWKz8](https://www.youtube.com/watch?v=Zamh36RWKz8) · Control Your Agent With Hooks | AWS Developers | 已翻译（用户确认） | 跳过重复翻译 |
| [Fbr_Solax1w](https://www.youtube.com/watch?v=Fbr_Solax1w) · Introduction to Agent2Agent (A2A) Protocol | Google Cloud Tech | 已翻译（用户确认） | 跳过重复翻译 |
| [_2uQUmZHmCA](https://www.youtube.com/watch?v=_2uQUmZHmCA) · How AI agent skills actually work (in 5 minutes) | Google Cloud Tech | 已翻译（用户确认） | 跳过重复翻译 |
| [dWumWR3JK3o](https://www.youtube.com/watch?v=dWumWR3JK3o) · Foundations of Secure MCP: Architecture and Threat Model | Google Cloud Tech | 已翻译（用户确认） | 跳过重复翻译 |

**未来操作规范**：新视频默认 `Not Translated`；提交后记录 `Submitted/Running` 和 HeyGen ID；确认成功后改为 `Translated` 并保存结果 URL；失败标记 `Failed`。每次更新先读取 main 最新文件，并检查 HeyGen 账号历史作品（包括非本次对话创建的任务），按 YouTube ID 合并原路径，不复制条目。结果 URL 可能随 HeyGen 保留策略失效，翻译状态和任务 ID 仍须保留以防重复扣费。

## 3. 第一轮学习路线（精选 11 节，约 89 分钟）

先学通用概念，不必按播放列表一次刷完；其余 A 级课可按主题补齐：

1. [AI agents explained](https://www.youtube.com/watch?v=Zqno_vux6d8)（8:29）— LLM / Agent / ReAct。
2. [AI agent design patterns](https://www.youtube.com/watch?v=GDm_uH6VxPY)（8:21）— Single / Sequential / Parallel。
3. [3 Advanced AI agent design patterns](https://www.youtube.com/watch?v=89KKm_a4M7A)（8:00）— Router / Loop / Agent-as-Tool。
4. [How MCP actually works](https://www.youtube.com/watch?v=cGuyrANVi4A)（7:58）— MCP 角色。
5. [MCP vs API](https://www.youtube.com/watch?v=185XGEMefgc)（12:25）— 协议边界。
6. [Short-term memory](https://www.youtube.com/watch?v=vfVcDUCucSs)（6:03）— Session / State。
7. [Persistent memory](https://www.youtube.com/watch?v=HDqzJJhZsxw)（7:24）— 跨会话保存。
8. [Long-term memory](https://www.youtube.com/watch?v=KZPo15M2DbM)（6:44）— Recall / Memory Bank。
9. [Context engineering](https://www.youtube.com/watch?v=BBPQYtR7oUk)（10:05）— Context 选择与压缩。
10. [Foundations of multi-agent systems](https://www.youtube.com/watch?v=pX0_iIfRilU)（5:17）— Agent 分工。
11. [The agent evaluation revolution](https://www.youtube.com/watch?v=WZZLtwnZ4w0)（8:32）— Agent 评估。

**第二轮推荐**：按 [Harness](#topic-harness)、[Graph](#topic-graph)、[Skills](#topic-skills)、[RAG](#topic-rag)、[Safety](#topic-safety) 和 [Production Reliability](#topic-production) 逐步补齐，最后进入 [Self-Improving Agents / RSI](#topic-rsi)。原第二轮推荐包括：Workflow Communication、Evaluation in Practice、MCP 实操三选一、The Omni App Memory Architecture；每节均须符合 ≤20:00 的硬标准。

**轻量实战验证**：构建一个无 Voice/Vision 的 Document / Research Assistant：单 Agent + Tool → Session State → Persistence → MCP Tool →（确有必要时）Router / Worker → 10 个测试用例的 Tool Selection、成功率、失败恢复 Evaluation。

## 4. 视频来源与系列入口

- [Google Cloud Tech：AI Agent Crash Course 播放列表](https://www.youtube.com/playlist?list=PLIivdWyY5sqLNeW9MPxldbbevMEJGMWBG)
- [LangChain 官方 YouTube 频道](https://www.youtube.com/@LangChain)
- Modern AI Agents: From Theory to Production：六节直达链接见各 Topic；未核实唯一官方 Playlist ID，不猜测。
- The Omni App：仅纳入通用 [Memory Architecture](https://www.youtube.com/watch?v=8C4bh59FtsI)；其他 Voice / Vision 专项暂缓。
- 技术核验：[Google ADK 官方文档](https://google.github.io/adk-docs/) · [Google Cloud Agent Architecture 官方文档](https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components)

## 5. 视频条目长期模板

未来逐条核验后按主 Topic 添加标准条目（现有紧凑表格可逐步转换，不能复制重复 ID）：

- **英文标题 / 直达 URL（11 字符 Video ID）**、**发布频道 / Publisher**、**主讲人 / Presenter（未核实标待核）**、**所属系列**、**YouTube 发布日期（唯一日期列）**、**准确时长**。
- **主 Topic**、**中文重点 / 适合阶段**、**A/B/C 推荐级别**、**去重依据：对照已有课、重叠知识点、独有新增知识点及新增/替代理由**。
- **综合评分及五个分项**（相关性 /30、准确性 /25、清晰度 /20、结构 /15、时长密度 /10）。
- **通用原理 / 长期学习价值 / 跨平台迁移理由**、**所涉框架和版本**（仅作辅助示例时记录）、**状态**（Current / Evergreen / Needs Review / Outdated / Unavailable）、过时风险/审核依据（非日期列）。
- 无法证实的字段留空或标“待核”，不要猜测。

## 6. 每月 YouTube 短课索引更新流程

1. 通过 GitHub Connector 完整读取 `main` 上最新的 `AGENTS.md`、本索引及各自 blob SHA，重新阅读第 1 节选课标准。
2. 检索 **≤20:00** General-purpose Agent Engineering 概念短课，先按 §1.1 的通用性、长期价值和原理优先准入，再评分。检查上次扫描后发布的视频，也主动补查尚未收录的经典概念课，不限于最近发布；历史视频须按真实发布日期记录，不冒充新发布。每次检查 Google Cloud Tech 和 LangChain 官方频道，并留意 IBM Technology、其他厂商官方频道及优质教育者；按内容而非厂商筛选。
3. 对每条候选先确认可迁移知识点、长期价值和平台依赖程度，排除以特定平台为主的教程，再核验视频 ID、**Publisher / Channel 与 Presenter（分别记录，未知主讲人标待核实）**、YouTube 原始发布日期（唯一日期列）、时长、可访问性、实际内容；**按 §1.4 在评分前进行全索引及本批候选的 Video ID + 语义内容双层去重**，记录对照课程、重叠内容、独有知识点和处置理由。高度重复直接排除，明显更优者仅作为替代；有实质知识增量才允许新增，优先最多 5 条高质量新课。
4. 既有视频每月检查可用性 / 技术时效，按第 1.6 节的发布日期与阈值分级审核；不为每个视频添加内容更新/最后技术审核日期。确认过时内容注明原因并移至归档而非直接删除，暂无法核实则保留 `Needs Review`，不得把旧视频充作当月新增。维护按 Topic 的学习顺序与课程重叠备注。
5. 有实质变更时重读最新 SHA，合并并提交本索引原路径。冲突后重新读取并合并。中文报告列出新增、过时、归档、替代数量和实际 Commit 链接，未成功写入时说明原因。

## 7. 过时与失效视频归档

_目前无已确认过时/失效条目；候选待核状态不是“已归档”。未来归档保留原始 YouTube 发布日期、原因、替代课程及已翻译 ID 的交叉引用，不另外设置日期字段。_
