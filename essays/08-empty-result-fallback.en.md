# Curating by page count touched 0.3% of traffic: query-led diagnosis, empty-result BM25 fallback, and a standing real-query benchmark

[中文](08-empty-result-fallback.md) · English

> Field notes. Live observations, production probes, and offline replays below come from small internal samples and are reported only as coarse proportions or confidence intervals. The configuration-key example is synthetic.

When a team memory store gets messy, the obvious place to start is wherever there are the most pages and the untidiest entities. Checking two weeks of real search requests taught us that this instinct sent curation into quiet corners almost nobody queried. The bigger surprise came next: even after switching to high-traffic scopes to split entities and enrich wording, held-out Top5 still barely moved. The answers were already in the corpus; the primary retrieval path was simply returning empty results.

This essay traces that shift from page-count curation to query-led diagnosis: why three reasonable governance passes left Top5 flat, why an empty-result-only BM25 fallback is a safer first step than blanket fusion, and how we turned a one-off audit into a standing paired benchmark.

## Why three governance passes left Top5 flat

Lining up our recent small-sample experiments shows three walls in a row:

| Pass | What we tried | Observation (small internal sample) | Decision |
| --- | --- | --- | --- |
| Curate by page count | Prioritize long-tail spaces with many pages for leaf splitting and re-attachment | Recomputing two weeks of search exposure showed that the already-curated long-tail spaces accounted for about **0.3%** of requests, while top-priority spaces covered slightly over half. A curated large entity had zero exposure hits in verified top-five logs. [E057](../experiments/E057-traffic-aware-governance/README.md) | Stop scheduling retrieval curation by page count. Prioritize diagnosis by request volume and observed failure modes. |
| Split high-exposure entities by real queries | Pick high-exposure entities, cluster real development queries (keeping source sessions and near-duplicates separate from holdout), and split leaves | Most proposed topics already matched existing leaves, leaving very few safe link edits. In live before/after checks, held-out Top3 was flat and Top5 held at about **78%**. Top1 rose about 4 points, but none of the improved queries touched the edited pages or entities, so the shift could not be attributed to splitting. [E058](../experiments/E058-query-led-entity-splitting/README.md) | Pause leaf splitting as a retrieval lever on these entities; evaluate attachment and navigation separately on structure goals. |
| Enrich high-traffic pages with common phrasings | Sample empty and unacknowledged queries from high-traffic spaces, draft sourced footer additions from dev queries only, and rebuild the lexical index offline | Single-draft and combined runs left **Top1, Top3, and Top5 flat**, with no draft worth shipping. Most scorable holdout queries lacked reference pages in historical top-five logs in the first place. [E059](../experiments/E059-high-traffic-content-enrichment/README.md) | Diagnose why existing answer pages were missed or filtered before editing copy; keep earlier targeted-edit evidence [E052](../experiments/E052-targeted-content-enrichment-live/README.md) scoped to verified content gaps. |

The third wall was the real clue. In [E059](../experiments/E059-high-traffic-content-enrichment/README.md), existing answer pages were already findable from the original query wording under a frozen lexical index. Adding more phrasings or tidier folders could not fix a retrieval path that was dropping pages it already had.

## Per-query diagnosis: every audited miss sat in the top two of BM25

In [E060](../experiments/E060-missing-page-diagnosis/README.md), we audited a small batch of misses drawn deliberately from empty-result and unacknowledged queries, aligning four views per query: historical visible results, the frozen corpus, frozen BM25 rank, and fusion replay.

The pattern was blunt (small internal sample, offline diagnosis):

- **Roughly one-third of audited misses originally returned empty results.**
- **Every audited miss had its reference page in the top two of frozen BM25.**
- Under fusion replay, only a very small number of queries still fell outside the top five.
- At audit time, the lexical path was switched off for the affected scopes.

The audit also exposed an observability blind spot: **pre-fusion candidates were not logged historically**, so only post-filter, truncated visible results remained. Without pre-fusion snapshots, we could not separate raw vector misses from strict threshold filtering or rank displacement on a per-query basis.

A synthetic example illustrates how this happens in day-to-day coding. Suppose a team convention page records the ceiling and rollback rule for a configuration flag called `retry_backoff_cap_ms`. While debugging a timeout, a coding agent searches team memory using that exact identifier or a terse error token. When a scope relies solely on dense retrieval—less sensitive to rare literal keys—and applies a similarity cutoff, the primary path returns nothing at all, even though BM25 on the exact same corpus puts the convention page at rank one or two.

## Why fall back to BM25 only on empty results instead of flipping full fusion everywhere?

Seeing every audited miss land in BM25's top two makes it tempting to turn on full lexical-vector fusion everywhere at once. Two prior findings argued for restraint:

1. **Full fusion trades gains against per-query regressions.** On our fixed real-query set, full lexical fusion lifted net Top5 offline, yet it also pushed some previously answered queries out of Top5 or Top1 ([E061](../experiments/E061-empty-result-bm25-fallback/README.md)).
2. **Higher retrieval coverage does not guarantee higher live adoption.** In an earlier single-scope rollout of lexical-vector fusion, complete top-five coverage on frozen held-out queries jumped from 56.9% to 71.5% (+14.6 points, paired 95% CI +7.6 to +21.5), but two-hour primary-hit adoption later moved from 22.6% to 10.4%. The control-adjusted difference was −8.2 points (95% CI −17.7 to +1.3, crossing zero), and shifting the split one day earlier moved it to about −0.8 points ([E032](../experiments/E032-keyword-fusion-live/README.md)). Lowering dense weights rescued a few real queries offline at the cost of regressing independent holdouts ([E060](../experiments/E060-missing-page-diagnosis/README.md)).

So in [E061](../experiments/E061-empty-result-bm25-fallback/README.md) we chose a narrower, reversible first move: **run BM25 fallback only when the primary path returns empty**.

The guardrails are simple:

- **Never alter the order when the primary path is non-empty**, protecting queries that already work.
- **Skip duplicate lexical work** in scopes where full fusion is already active.
- **Keep it off by default**, verify shadow configuration first, then roll out scope by scope.

Offline paired results on the fixed real-query set (small internal sample):

| Metric | Production response baseline | Empty-result BM25 fallback | Notes and caveats |
| --- | --- | --- | --- |
| Reference-query Top5 hit rate | ~79.8% | ~84.4% (**+4.6 points**) | Paired 95% CI roughly +1.8 to +7.3 |
| Per-query regressions | — | **0 observed** | Non-empty primary responses keep their original order |
| All-query empty rate | ~1 in 4 | **under 4%** | Most newly non-empty queries still lack reference labels; relevance remains to be checked |

The caveats matter just as much as the gain. First, offline replay used filtered, truncated historical responses as the dense proxy and API empty responses to approximate primary-path empties. Second, dropping empty responses from roughly a quarter to under 4% does not prove every recovered hit is relevant, since most newly non-empty queries do not yet have verified reference labels. Third, while health probes and small-scope shadow config readback passed in production, real trigger rates, recovered relevance, latency, error rates, and live response gains still need a live observation window before broader rollout.

## Turning one-off diagnosis into a standing benchmark and honest attribution

Spending effort on 0.3% of traffic and struggling to attribute live changes both trace back to the same gap: we lacked a standing real-query benchmark with clear denominators and per-query regression checks.

In [E062](../experiments/E062-real-query-benchmark/README.md), we froze that audit workflow into a permanent regression gate:

1. **Stratify real traffic instead of curating ad hoc prompts.** Draw equal allocations from high-priority scopes across three strata: **adopted hits**, **primary hits without acknowledgment**, and **empty results**. Deduplicate by source session, normalized text, and near-duplicates, and isolate fresh blind holdouts from development queries by session.
2. **Read the source text before freezing labels and supersession chains.** Screen candidate pages, then read the body to verify object, scope, and version. Check supersession chains by stable page ID within scope and block scoring on missing pages, cycles, or dead endpoints. Keep content gaps and undecided queries in the ledger, and put **only verifiable reference queries in the TopK denominator** while reporting all-query and scorable-query empty rates separately.
3. **Run paired probes with identical parameters and list every regression.** Probe each query multiple times with the same production interface and take the majority; compute stratified bootstrap intervals across scopes and strata, and explicitly list every query that drops in Top1, drops in Top5, loses a visible candidate, or turns empty.

Initial production probe baseline (small internal sample; equal scope allocation with deliberate empty-result coverage, so rates describe this benchmark only):

- Roughly half of queries have verifiable reference pages; on that denominator, **Top1 is ~43%, Top3 ~72%, and Top5 ~80%**.
- Roughly one-quarter of all queries return empty, and about **6%** of scorable queries return empty.
- Pre-fusion candidate snapshots are still absent, so verification stops at visible returned candidates.

Live adoption swings need the same discipline around denominators and filters:

- **No acknowledgment does not mean wrong result.** In [E057](../experiments/E057-traffic-aware-governance/README.md), unacknowledged queries are useful for sampling investigations, not as a standalone correctness label.
- **An apparent drop can be dominated by a single cohort.** In a weekday- and window-matched weekly comparison (small internal sample, [M5 weekly adoption attribution](../plans/team-memory-quality/m5-evaluation.md#采纳周环比归因)), reference acknowledgment within 10 hours across the first three searches appeared to fall by about 15.5 points. Applying the same filter to both weeks to exclude a concentrated late-evening cohort lacking matching upload records narrowed the drop to about 6.2 points—that one cohort explained roughly 60% of the apparent decline, while its origin and the remaining drop stay open. Live reports should therefore publish the raw figure, the matched-filter figure, and direct task-use evidence side by side.

## Next: close the empty-result gap, then close the 43% to 80% Top1 gap

Putting [essay 07](07-typed-memory.en.md) and this note together gives a clear sequence (see the [roadmap](../plans/team-memory-quality/README.md)):

1. **Validate empty-result BM25 fallback in shadow and roll out scope by scope** ([E061](../experiments/E061-empty-result-bm25-fallback/README.md)), gating expansion on per-request visibility, recovered relevance, latency, error rate, and paired regressions.
2. **Attack the gap between ~43% Top1 and ~80% Top5** ([E062](../experiments/E062-real-query-benchmark/README.md)): for many queries, the right page is already visible in the top five but misses rank one. Test in-pool ranking changes specifically on those visible-but-not-first misses while guarding Top5, wrong-page rate, and latency.
3. **Log pre-fusion candidates and test structured fact-level relations**: pre-fusion snapshots separate dense misses from filter drops, while fact-level relations (fact, objects, source, and time) can be tested in a read-only projection under a fixed ranking and reading budget ([essay 07](07-typed-memory.en.md)).

Team-memory retrieval rarely suffers from a shortage of clever rankers. More often it suffers from not checking where real queries actually land, whether the answer is already sitting in the corpus, and whether a zero-regression fallback can close the obvious hole before touching everything that already works.
