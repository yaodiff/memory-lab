# M4 结构：个人偏好与实体关系

[← 总览](README.md) · [GitHub milestone](https://github.com/yaodiff/memory-lab/milestone/4)

## 目标与退出条件


- 目标：个人偏好只对其所有者生效；实体关系有类型并受检查。
- 退出条件：检索中没有跨用户泄漏；关系的效果在足够长的窗口里测过。
- 状态：有类型关系离线消歧仅在定向标注切片救回首位、样本外零救回且各有首位退步，排序接入暂缓；单范围入库结构化关系元数据一周试点已上线，待核验真实抽取质量。

## 下一步 Task：带事实、对象、出处和时间的关系（[#107](https://github.com/yaodiff/memory-lab/issues/107)）

以下扩展 [#26](https://github.com/yaodiff/memory-lab/issues/26) 的关系验证，先用离线标注回放与只写版本元数据的入库试点验证质量，暂不接入线上排序。 [E054 下钻](../../experiments/E054-entity-drilldown-navigation/README.md) · [E055 时间和版本](../../experiments/E055-dedup-time-and-literal-replay/README.md) · [E067 试点与入库试标](../../experiments/E067-typed-relation-pilot-and-ingest/README.md)

- [x] **小型契约与离线消歧试点。** 已完成事实、对象、出处与时间/版本字段定义及固定前五消歧回放。定向切片救回部分首位，范围外与独立留出零救回且各有 1 题因未标注精确答案被有标注相关页压过而退步，可核日期有效期正例为 0%。 [E067](../../experiments/E067-typed-relation-pilot-and-ingest/README.md)
- [x] **入库元数据单范围一周试点上线。** 落地默认关闭的入库结构化关系抽取（仅写入页面版本元数据，不改动正文、索引与排序），已通过单测与隔离夹具核验并仅在单一高流量范围开启一周采集与到期自动关闭。 [E067](../../experiments/E067-typed-relation-pilot-and-ingest/README.md)
- [ ] **验收真实抽取质量与样本外收益。** 试点积累真实版本后，按冻结协议双盲核查事实覆盖率、对象精确率、出处可读性与模型/人审成本，并在与历史标注会话隔离的独立留出集上配对复验对象与时间/版本信号，未达标不接入线上排序。
- [ ] **验证有效期、取代与实体路由。** 承接 [E040](../../experiments/E040-cross-category-supersession/README.md)，先积累足够可核日期与版本正例，再与普通实体导航在同主榜、同预算下配对比较对象识别、有效出处找齐与误路由。
## Issue：归叶、带出处关系与推广（[#99](https://github.com/yaodiff/memory-lab/issues/99)）

- [x] Task：[E044](../../experiments/E044-leaf-coverage-live/README.md)（内部小样本）。生产归叶率约 80.3%→95.0%，必要证据前五找齐没有显著改善。
- [x] Task：[E045](../../experiments/E045-entity-structure-ranking/README.md)（内部小样本）。四种结构进主榜方法均未过影子门槛，保持离线。四种做法偏保守且触发有限，向量检索使用归叶前快照，生产实体结构目前仅用于关联页、尚未进入主榜候选生成。两段检索复测显示实体扩候选的上限低，后续的规则池内重排也未过线，见 [E049](../../experiments/E049-entity-index-two-stage/README.md) 和 [E053](../../experiments/E053-rule-based-in-pool-reranking/README.md)。
- [x] Task：[E043](../../experiments/E043-curation-rollout-waves/README.md)（内部小样本）。第二波仅部分范围过闸，第三波候选复核过线后的生产验收仍只覆盖少量计划行。
- [x] Task：按页数选中的治理批次只占小部分搜索流量，按真实问法拆高曝光大实体也未提高前五命中。 [E057](../../experiments/E057-traffic-aware-governance/README.md) · [E058](../../experiments/E058-query-led-entity-splitting/README.md)
- [ ] Task：按范围核验归叶与带出处关系，保留逐批读回、冻结探针和回滚门槛。针对导航和写入归属独立衡量收益。

## Issue：个人偏好按所有者生效（[#25](https://github.com/yaodiff/memory-lab/issues/25)）

- 结论：行（实现），泄漏测试待补。
- [x] Task：不认人的搜索会把 A 的偏好给 B。改为所有者标签加按发起人过滤。结果：行。
- [x] Task：任务书把个人偏好判为隐藏、审计直接放行。结果：不行，大批个人页被误隐藏，已恢复。夜间任务一律保留个人页。
- [ ] Task：#25 合成多用户库上做泄漏测试，包括夜间维护之后。

## Issue：实体关系的类型与检查（[#26](https://github.com/yaodiff/memory-lab/issues/26)）

- 假设：有类型的关系可以让 Agent 更容易看到有价值的记忆，也许能减少纠正。结论：说不清。
- [x] Task：先单独做「主题」层来补结构。结果：放弃（用户判断是本末倒置：关系稀说明实体质量不过关，应修数据）。
- [x] Task：参考业界关系词表，限定成对的正反向类型，删掉含义模糊的「相关」；写入检查拦截新增的格式问题。结果：行。「相关」的删除在抽检未达门槛时就写了线上，之后用补丁修正。
- [x] Task：拆分循环自动继续。结果：不行，越过了范围，撤回。
- [x] Task：按明确对象拆分大实体，核对归属后补挂遗漏的经验与决策。结果：**Inconclusive**（内部小样本）。批次回放的全局前五错页率基本持平。全局题单中未触及改动页的问题无法衡量该批效果，需用分实体题目补测。
- [ ] Task：#26 约定前后窗口、分母和最小可检出差异，再看每百会话纠正次数。

## Issue：可视化（无 issue，已完成，不属于 Lab 范围）

- 结论：说不清。知识地图的多版视觉方案多次被否，最终方案不放进 Lab。
