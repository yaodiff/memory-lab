# When top-result adoption drops, audit ranking and attribution

[中文](09-top-result-adoption.md)

A memory search returns a knowledge page and a relevant short note. The assistant cites the note, yet the weekly report marks the search as a first-result miss. Two questions matter here: why the note ranked first, and whether the attribution endpoint could recognize its ID.

## Audit the denominator

The weekly rate counts deduplicated search groups with a valid first result. The numerator counts groups whose first result was cited in the same conversation within the attribution window. A note could count in the denominator even when the endpoint could never match a citation to its ID.

In the anonymized weekly comparison in [E072](../experiments/E072-weekly-top1-attribution/README.md), the rate went from about 30.6% to 28.0%. Matching the observation windows still left a decline of about 2.4 percentage points. Removing verified groups where short notes occupied the first slot and no attribution could be matched explained roughly 1.3 points through denominator dilution. A change in client mix accounted for about 0.15 points, leaving about 1.05 points unexplained. These are approximate decompositions, so the rounded components need not add up exactly to the difference between the displayed endpoints.

Removing groups is a sensitivity analysis. It shows how the rate changes when those groups are excluded. It supplies no counterfactual for which result would have surfaced after the fix or which one the assistant would have cited. The audit covered a subset of spaces, and late citations could backfill for up to seven days.

## Repair display order and attribution separately

[E073](../experiments/E073-short-note-ranking-and-adoption/README.md) records two changes. When the same batch already contains a knowledge page, ranking reserves the first slot and the required slots for knowledge pages. Short notes can still supplement the batch. Attribution accepts eligible original note IDs, verifies the user, space and source, matches the most recent eligible retrieval in the same conversation, and handles duplicate reports through an idempotent write.

Verify each change on its own. If a page ranks first and the assistant cites only the note at rank two, credit the note and leave first-result adoption false. If it cites both, attribute each citation according to the displayed position. Include separate cases for a different user, a different space, unknown IDs and repeated reports.

## What the rollout evidence establishes

In a small readback sample before the ranking change, short notes occupied nearly one fifth of first-position entries intended for knowledge pages. The post-change sample contained no such entries. The attribution smoke test accepted eligible IDs and processed zero unknown IDs. The test calls did not write to the database, and the earliest live window contained no matching organic adoption. A sustained recovery still needs matched organic citations and a mature reporting window.

To investigate the next drop, join three records for each search group: the displayed type, ID and rank, the citation received and its handling outcome, and when and how the dashboard counted the group. Any of the three layers can produce the same downward line. Each repair has a different place to verify it.
