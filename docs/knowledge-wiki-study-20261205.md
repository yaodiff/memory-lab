# Knowledge Wiki 学习笔记：先编译知识，再按需读取

研究日期：2026-12-05。Refs #111。本文是资料研究，不是复现实验或生产变更。

结论：最值得学的是把“读原证、核实、组织导航、回答问题”分开，并按输入清单验收；不是照搬多 Agent 数量。官方方案面向缓慢变化、反复查询的文档库，不直接等于持续写入的共享团队记忆。

## 资料与证据边界

| 资料 | 本次实际取得 | 可支持的结论与缺口 |
| --- | --- | --- |
| [知乎文章](https://zhuanlan.zhihu.com/p/2112247590549038911) | 未取得正文；直连是验证页，文章 API 为 HTTP 403，浏览器返回限制访问码 40362；精确编号搜索无结果 | **文章要点未完成**。标题、作者、论点均不推定，不把下列源码分析算作文章摘要。需获得可读正文后补读 |
| [B 站短链](https://b23.tv/4Fk0ARK) → [正式视频页](https://www.bilibili.com/video/BV1wLk4zKEvS/) | 页面初始化数据中的标题、完整简介，以及公开评论；播放器接口成功但字幕列表为空 | 视频正文未转录。以下“视频要点”仅来自简介；评论只是观众反馈，不能证明实现 |
| [官方 README](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/README.md)、[notebook](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/distill_documents_into_knowledge_wiki.ipynb)、[工具源码](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/utilities.py)及三份角色提示词 | 固定版本 `4a4224b`，读取 notebook 所有代码/说明单元及相关源码 | 以下架构机制来自源码；没有启动付费建库，保存输出是上游记录，不是本次运行 |

没有取得的文章内容保留为空缺，不编造摘要；本笔记也不声称观看过视频全部画面。

## 两份资料各自要点

**知乎文章：待补读。** 当前只有用户提供的地址，无可核验正文，不能给出文章自己的三到五条观点，也不能判断它与视频是否同源。

**视频简介可核对的要点：** 标题为《详细拆解Anthropic开源knowledge-wiki工程化方案》。简介介绍离线编译与在线检索的分工；按 Lead、Extractors、Resolver、Analyzers、Organizer 讲解“1 个主控 + 4 类工作角色”；强调共享 schema、原证引用、冲突保留；提及约十六美元建库、约二百四十问回本，以及单文件上限和并发丢行。简介还链接了第三方 [knowledge-wiki-se](https://github.com/RCliang/knowledge-wiki-se)，本次未审核该分支，不能把它的自部署能力算作官方能力。评论关注主控不读原文、不碰 Wiki，源码也能独立核实这一分工。

视频简介中的成本结论须加条件：十五分之一是“小模型读 Wiki”相对“大模型搜原文”的每问价格；不是同模型压缩率，更不是所有任务的成本降幅。

## 架构与关键路径（源码证据）

### 1. 页面结构与导航

[notebook 的 WIKI_SCHEMA、STEERING](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/distill_documents_into_knowledge_wiki.ipynb)定义 Markdown + YAML frontmatter + wikilinks，而不是先搭图数据库。

| 页面 | 责任 |
| --- | --- |
| `_schema.md` | 每个写者先读、不可自行改写的结构和写作约束 |
| `_index.md` | 按领域分组的目录；开头至多四十行导航，给每类问题一到三个起点 |
| `entities/<slug>.md` | 规范身份、别名、类型和分主题事实；长页超过约八千字符增加至多三十行的 Current picture，保留冲突与历史提醒 |
| `relations/<doc-slug>.md` | 按来源文档隔离关系，带主客体、关系、有效起止和来源 |
| `metrics/<doc-slug>.md` | 数值、定义口径、期间和来源；不同定义不能强合并 |
| `open_questions/<doc-slug>.md` | 一行一个证据缺口，不把猜测写成事实 |
| `escalations.md`、`SKILL.md` | 风险优先级清单及短阅读说明；查询先从目录进入 |

稳定 slug 与 aliases 用来消歧，创建前查相近拼写。一个实体一页不意味着所有主题必须塞进超长页；上游单文件存在容量上限。

### 2. 引用出处与冲突

输入转换为带 `[SOURCE: ...]` 头的文本。实体每条事实都附来源和 as-of 日期；关系保存有效区间，指标保存定义和期间。不同口径并列；已明确取代的旧值关闭有效期并保留历史，无法判断的冲突保留双方来源，不由模型强行裁决。只允许说“这份文档没有”，不从单次搜索推导“全局不存在”。这些是提示约束，不等于形式化的语义证明。[来源：notebook](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/distill_documents_into_knowledge_wiki.ipynb)、[analyzer](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/prompts/analyzer_system.md)。

### 3. 编译、核实与增量边界

顺序为：来源文本分批 → extractor 并行抽取 → resolver 限量补证 → analyzer 按批核对 → organizer 独占整理 → Python 检查平台运行记录和文件覆盖 → 只读回答。每批源文本约不超过十二万字符，这是字符预算，不是 token 数。主控只编排和汇总，不直接读文档、改 Wiki。抽取批次再次失败就停止后续阶段，避免缺文档的 Wiki 被误当完整知识库。[来源：lead](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/prompts/lead_system.md)、[notebook](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/distill_documents_into_knowledge_wiki.ipynb)、[utilities 的 check_build](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/utilities.py)。

**增量不应夸大。** notebook 的 Next steps 明说新文档需要新的 build run；它没有在本例交付按变更依赖精准重算的常驻同步器。Dreaming 是引用的另一套流程：将分析会话导出，在 Wiki 副本上跑 analyzer → organizer，要求整理、引用而非从会话猜测补事实；审阅副本后才切查询方。不能把“参考了 dreaming 方法”写成“已经验证无人值守夜间增量”。

### 4. 整理、去重、失效和并发

[analyzer](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/prompts/analyzer_system.md)可增补并局部修订，但不做跨页合并、重命名、清空；[organizer](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/prompts/organizer_system.md)在没有其他写者时统一合并、改名、重定向，并保留所有事实和日期。合并先留下 MOVED TO 桩、修复全库旧链接；[utilities](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/utilities.py)只清除目标存在的转移桩。撤旧保存历史，不是按年龄批量删页。

关系、指标和问题按来源文档单写者；实体页仍共享。写后读回、缺行合并重试，竞争多轮失败可转独立页并链接。**这不是锁或 CAS。** [README](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/README.md)仍报告最忙实体页约百分之五已写行丢失，并说明单文件一百 KB 上限。后验检查覆盖运行和结构，不能证明每个事实无遗漏。适合借鉴分阶段所有权，不宜接受这一丢失率作为共享记忆的标准。

### 5. 成本控制与适用范围

[notebook](https://github.com/anthropics/claude-quickstarts/blob/4a4224b/managed-agents/knowledge-wiki/distill_documents_into_knowledge_wiki.ipynb)按阶段选模型，开跑前估价、超预算停止，运行时设 session budget；按输入长度分批，查询每题新会话且只读，避免查询猜测污染知识。短目录、事实短行、长页导语降低后续读取量。

上游基准报告小模型读 Wiki 每答约 0.0056 美元、分数 91.9；大模型搜原文约 0.086 美元、分数 92.8。分数为百分制，报告区间分别为 95% 区间 ±0.7、±0.5，由两个评审模型评分；这是上游特定财报任务，不是我们的效果。平均建库约十九美元，保存的单次运行约十六美元，不能混为同一读数。十九除以两臂每问价差约等于二百三十六，因而称约二百四十问回本。若用同一小模型搜原文作基线，每问约 0.0066 美元，节省幅度大幅缩小。

真正的收益应计算：建库 + 维护重建 + 查询 + 失败重试，并同时看质量。慢变、常问的库才有摊销空间；快速变化、低复用或必须实时查原证的问题未必划算。本次没有复现基准，也没有测本地节省比例。

## 对 Memory 整理可借鉴的五条（脱敏建议）

下表“已有做法”是方法对照，不是本次生产验收；“建议”均尚未实施。只描述通用机制，不发布私有实现、运行数据或样例。

| 可学之处 | 已有做法 | 对方做法 | 建议怎么改 | 预计收益与代价 |
| --- | --- | --- | --- | --- |
| 任务导航与摘要职责 | 实体概览、主题和独立事实分层 | 短入口目录；长页导语交 organizer 维护 | 固定每类问题的少量入口；仅受影响实体重算摘要，正文抽取不反复重写导语 | 少读长页、降低互相覆盖；需测入口遗漏和摘要新鲜度 |
| 来源作为批处理单元 | 关系有出处，按对象与范围拟最小改动 | 关系、指标、缺口按来源隔离写，最后合成视图 | 暂存按 source revision 输出候选，按目标页汇总后走原写入闸门；不替换稳定实体身份 | 易审计、少争写；多一份来源到目标映射与清理责任 |
| 缺口与冲突单列 | 同范围现行结论唯一，缺证暂缓 | open_questions、CONFLICT、限量 resolver；拒绝无证裁决 | 批次回执分已证实、可补证、证实无法解决；同范围冲突待核，不自动让新日期获胜 | 防止缺失伪装完成；需避免待核队列无限增长 |
| 内容判断与重组分阶段 | 夜间维护带检查和回滚 | analyzer 增补核实，organizer 独占合并和改名 | 先冻结局部候选，再单写者执行跨页合并；迁移引用检查全部通过后再发布 | 减少跨页竞态；串行阶段更慢，要保留版本比对与回滚 |
| 用完整性和总账验收省 token | 计划用脚本批处理机械问题，模型仅判断正文 | 输入清单覆盖、平台记录核查、预算预检和每题新会话 | 给每项输入一个终态与回执；报告整批 token、失败返工和每个合格结果的成本；不要用长主会话盯执行 | 降调度开销且能追责；新增清单与成本归集，但不得削弱质量闸门 |

最小试验建议：冻结一小批公开或合成材料与同一问题集，旧流程和分阶段流程各跑一次；比较原证覆盖、冲突保留、错挂/漏写、读取量、总 token 与人工复核时间。移除任一闸门后变快不算优化。先验证机制，再讨论是否扩大。

## 本次验收与未完成项

- 已有：视频简介/评论与字幕可用性检查，固定官方源码、结构与方法对照。
- 未完成：知乎正文研究，视频逐字稿（接口无可用字幕）。这两个缺口没有用仓库结论替代。
- 未执行：付费建库、线上 Memory 写入、定时任务、部署或合并；本次文档研究不适用线上版本验收。仓库检查与 PR 状态另见交付报告。
