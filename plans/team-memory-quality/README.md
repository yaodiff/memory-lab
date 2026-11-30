# Plan：团队记忆质量治理（写对、搜得到、用得上）

[← 方案索引](../README.md)

- 状态：草案
- 日期：创建 2026-11-19 / 最后更新 2026-11-30
- 总 issue：#17 / 拆出的实验：见下方各 milestone 的 issue（相关：E003 / #16）

## 背景与问题

团队记忆要帮到编码 Agent，要过三道关：[写对、搜得到、用得上](../../essays/01-three-gates.md)。我们在一个内部场景里用大约两周集中治理了这三道关。这份 plan 只写通用做法、取舍和步骤状态，结论是粗粒度的，来自小样本，不代表通用结论。

总体状态：

| 关 | 状态 |
| --- | --- |
| 写对 | 源头污染拦截与上层会话补证修复均已上线，24 小时进程稳定且硬拦明显减少；写入按线路退避已在生产短窗验证；事实抽取两臂首轮均未过线 |
| 搜得到 | 已合并个人笔记占位修复上线并经线上复测无回归；双无效影子开关已关停；首位三臂规则重排均未过线，短记录排序和采纳登记已分别修复；两项检索影子均未达放量门槛 |
| 用得上 | 记忆使用规则 48 小时未见新偏航或拒用后仍检索反例，会话等权采纳基本持平；摘要灰度与真实会话采纳仍待工作日窗口确认 |
| 少被纠正 | 尚未证实，要等足够长的同口径工作日观察窗口 |

另一个发现：我们自己的评测设置多次高估或掩盖了效果。这些失败方式单独记在 [评测教训](../../lessons/memory-eval.md)，写入与整理方面的在 [整理教训](../../lessons/memory-curation.md)。

## 目标 / 不做什么

目标：

- 让 Agent 在真实开发中少被纠正，而不是让记忆条数更多。
- 把「哪些做法有效、哪些无效、为什么」写成别人可以复用的取舍。

不做什么：

- 不在 Lab 里放内部系统的名字、数字、样例和链接。内部明细留在内部文档。
- 不把内部小样本结论包装成通用结论。需要数字的结论，用合成或公开数据在实验 issue 里复现。
- 不在这份 plan 里决定产品改动。需要交接时，走 `handoff/` 的公开交接卡。

## 方案

组织方式：Plan（本文）、Milestone（每个一个文件）、Issue、Task 四层。

- **Milestone**：对应 GitHub 上的 milestone，写目标、退出条件、状态。
- **Issue**：一个具体问题或假设，写结论（行 / 不行 / 说不清）。尚未做完或待验证的有真实 GitHub issue，链接写在标题里。已经做完的历史尝试不开 issue，只留在 task 里（标「无 issue」）。
- **Task**：issue 下的一次尝试，只写通用做法、结果、失败或放弃的原因。失败的尝试保留。

结论里的「行 / 不行」来自内部小样本，只代表那个场景；「说不清」表示样本太小、判官意见不一或效果混杂。

## 步骤：Milestone 总览

每个 milestone 一个文件，文件内按 目标与退出条件、Issue、Task 组织。

| Milestone | 状态 | Lab issue（未完成或待验证） | 文件 |
| --- | --- | --- | --- |
| [M1 写入质量](https://github.com/yaodiff/memory-lab/milestone/1) | 源头污染拦截与补引上层会话证据修复均已上线，24 小时进程稳定且硬拦大幅减少；单范围结构化关系元数据一周试点已开启。 | [#19](https://github.com/yaodiff/memory-lab/issues/19)、[#20](https://github.com/yaodiff/memory-lab/issues/20) | [m1-write-quality.md](m1-write-quality.md) |
| [M2 让 Agent 搜得到](https://github.com/yaodiff/memory-lab/milestone/2) | 已合并个人笔记占位修复上线并经线上复测无回归，首位三臂规则重排未过线；空结果补召及关键词融合继续影子，待自然流量补足。 | [#21](https://github.com/yaodiff/memory-lab/issues/21)、[#22](https://github.com/yaodiff/memory-lab/issues/22) | [m2-findability.md](m2-findability.md) |
| [M3 规范整合与去重](https://github.com/yaodiff/memory-lab/milestone/3) | 仅事件页冷藏已做生产分批，临时绕法改为人工定点补范围，规范整体退出条件仍待验证。 | [#23](https://github.com/yaodiff/memory-lab/issues/23)、[#24](https://github.com/yaodiff/memory-lab/issues/24) | [m3-consolidation.md](m3-consolidation.md) |
| [M4 结构：个人偏好与实体关系](https://github.com/yaodiff/memory-lab/milestone/4) | 有类型关系离线消歧样本外未过线、排序接入暂缓；单范围入库结构化关系元数据一周试点已上线，待验抽取质量。 | [#25](https://github.com/yaodiff/memory-lab/issues/25)、[#26](https://github.com/yaodiff/memory-lab/issues/26) | [m4-structure.md](m4-structure.md) |
| [M5 评测与度量](https://github.com/yaodiff/memory-lab/milestone/5) | 常驻真实问题集完成发版后线上配对复测；融合前候选池异步采样与零模型分析框架推进灰度；采纳评估并列会话等权口径；空结果改按成功且零实返计量。 | [#27](https://github.com/yaodiff/memory-lab/issues/27)、[#28](https://github.com/yaodiff/memory-lab/issues/28)、[#29](https://github.com/yaodiff/memory-lab/issues/29) | [m5-evaluation.md](m5-evaluation.md) |
| [M6 检索门控](https://github.com/yaodiff/memory-lab/milestone/6) | 事件护栏保留；外部仓守卫与双路检索双影子已关停并验证延迟回落；关键词融合高置信保护门控已发版但默认关闭。 | [#16](https://github.com/yaodiff/memory-lab/issues/16)、[#30](https://github.com/yaodiff/memory-lab/issues/30)、[#31](https://github.com/yaodiff/memory-lab/issues/31) | [m6-retrieval-gating.md](m6-retrieval-gating.md) |

## 下一轮执行顺序

1. [M5 / M2 先修采纳与空结果口径](m5-evaluation.md)。保留候选池采样，按首位类型和客户端分层，等采纳尾窗成熟后复核两项短记录修复。先采用成功零返回口径，再补实际注入量及可归因纠正。[E072](../../experiments/E072-weekly-top1-attribution/README.md) · [E073](../../experiments/E073-short-note-ranking-and-adoption/README.md) · [E076](../../experiments/E076-empty-result-and-negative-metrics/README.md)
2. [M2 / M6 保持两项检索影子](m6-retrieval-gating.md)。空结果补召先补自然触发、同请求实返、可见性、相关性和延迟，关键词融合先补足自然改序并复核首位退步。[E078](../../experiments/E078-empty-fallback-shadow-24h/README.md) · [E079](../../experiments/E079-bm25-fusion-shadow-24h/README.md)
3. [M4 验证原子事实及出处](m4-structure.md)。先补校准金标、原子项覆盖和出处校验，再用独立冻结集双盲验收。两臂首轮均未过线，维持暂停。[E074](../../experiments/E074-atomic-fact-contract/README.md) · [E075](../../experiments/E075-fact-extraction-pilot/README.md)
4. [M1 观察按线路退避的写入结果](m1-write-quality.md)。短窗已验证延期保护重试额度，继续看延期后恢复、最终成页和其他线路同口径成功率。[E077](../../experiments/E077-ingest-route-backoff/README.md)

[M5 评测](m5-evaluation.md)提供固定真实问题集、配对退步与新鲜盲测。空榜、命中、整组找齐和真实采纳分别报告。

## 待用户决定

- 是否继续把 milestone 里的待办升成实验（目前每个都是一个 issue，尚未开始）。
- 两份 lessons 是否要写成 essay（中英成对）。

## 偏差记录

- 2026-11-19：初版，按时间组织。
- 2026-11-19：按用户要求重组为 Plan、Milestone、Issue、Task；并按 milestone 建立了 GitHub milestone 与尚未完成事项的 issue（#19 至 #31，加上已有的 #16）。内部结论来自小样本，评测标注和判官都是模型，没有逐题人工校准。
- 2026-11-19：单文件过大，拆成 README 加每个 milestone 一个文件，内容不变。
