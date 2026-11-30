# E074 业界对标与可核验事实单元

- 结论：Inconclusive
- 日期：开始 2026-11-30 / 结束 2026-11-30
- Issue / PR：[#109](https://github.com/yaodiff/memory-lab/issues/109)
- 来源：2026-11-30 质量回顾，公开实现、规范和旧版双盲复核（自有场景小样本，仅发布脱敏摘要）
- 交接：无

## 假设

带可回读出处和生效范围的原子事实能否成为抽取验收单元？

## 做法

对照公开实现和标准。Graphiti 把事实和有效时间放在边上并关联来源 episode，Wikibase 把主声明、限定条件和参考来源分开，W3C PROV 说明来源实体、活动及责任如何表达。公开问答成绩与严格抽取通过率分别看。 [Graphiti 边实现](https://github.com/getzep/graphiti/blob/343a7bb/graphiti_core/edges.py#L228) · [Zep 论文](https://arxiv.org/abs/2501.13956) · [Wikibase RDF 规范](https://www.mediawiki.org/wiki/Wikibase/Indexing/RDF_Dump_Format) · [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)

## 数据

旧版约六成抽样单位的出处获双审确认，Wilson 95% 下界约 47%。常见缺口为合并多项断言、范围或状态多推一步、引用能打开却无法支持实际断言。

## 结论

一条事实表达一个可独立核验的主语、谓词和值，附范围、极性、状态与最小充分证据。证据绑定来源版本、片段和它支持的字段。区分发生时间、业务有效期、观察时点与入账时间。用切换证据建立取代关系，未知保留未知，冲突未决时并存，证据不足则缩小断言或拒抽。展示页保留版本及定位。

## 没覆盖的

这是一份待验证的定义。证据可回读、历史权限和语义支持需分别验收。抽取试跑见 [E075](../E075-fact-extraction-pilot/README.md)。
