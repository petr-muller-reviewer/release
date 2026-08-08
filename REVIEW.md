---
pr: openshift/release#83118
title: "Expand Tide Grafana dashboard with operational metrics"
head_sha: beae161108e20a56c609f46f7103f98ad20e81f9
base: main
reviewed_at: 2026-08-08T12:06:27Z
verdict: approve
refresh_log:
  - from: 034c8710ab7211bd910db5f5f099ca2f52191332
    to: beae161108e20a56c609f46f7103f98ad20e81f9
    note: >-
      PR merged (2026-08-07T20:41:13Z) with a rewritten/rebased branch (old
      head not an ancestor of new). tide.jsonnet net +151 lines. Re-reviewed
      full new content. Original blocking finding (merge double-count) and
      both should-fix findings are fixed; the sustained-4h nit's threshold
      was independently tightened (42->47) and now matches its description.
      One new should-fix found (NaN in queryDurationBucketHistoryPanel); dead
      locals (graphPanel/legendConfig) were already removed in this same
      rewrite.
---

Scope: `clusters/app.ci/openshift-user-workload-monitoring/mixins/_grafana_dashboards/tide.jsonnet` and generated `grafana_dashboards_out/tide_grafanadashboard.yaml`. PR is merged; this reflects the final merged content.

## Findings

### [should-fix] queryDurationBucketHistoryPanel divides by `total` with no `> 0` guard, unlike its sibling
- where: `clusters/app.ci/openshift-user-workload-monitoring/mixins/_grafana_dashboards/tide.jsonnet:374-389`
- concern: Each target is `'(%s) / (%s)' % [bucket(...), total]` with no `> 0` suffix. When a controller has zero queries in a 5m window, `total` is 0 and every one of the five series evaluates `0/0 = NaN` simultaneously. The sibling `prsReturnedHistoryPanel` (same file, ~line 648) guards the identical pattern with `'(%s) / (%s) > 0' % [bucket(...), total]`, producing a clean gap (log-scale axis explicitly relies on this — see its description) instead of a NaN render. `queryDurationBucketHistoryPanel` should apply the same `> 0` guard.
- excerpt: |
    .addTarget(prometheus.target(
        '(%s) / (%s)' % [bucket('1'), total],
        legendFormat='<1s',
    )).addTarget(prometheus.target(
        '(%s) / (%s)' % [bucket('5', '1'), total],
        legendFormat='1-5s',
    )) ...

## Resolved (since previous review at 034c8710ab7)

### [blocking] merges_sum lazy-creation correction was double-counting
- where: `clusters/app.ci/openshift-user-workload-monitoring/mixins/_grafana_dashboards/tide.jsonnet:707-728`
- resolution: `newSinceWindow` now uses `min_over_time(merges_sum[window] @ end())` (the first observed value in the window) instead of the value `@ end()` itself, matching the fix suggested in the prior review. Verified: `local newSinceWindow = 'sum(min_over_time(merges_sum[%s] @ end()) unless (merges_sum @ end() offset %s)) by (%s)' % [window, window, byLabels];`. A code comment now documents the rationale (`// value is min_over_time(merges_sum[window]). Crediting the current value ...`).

### [should-fix] `((plain) + (new)) or (plain)` dropped groups present only in the correction term
- where: `clusters/app.ci/openshift-user-workload-monitoring/mixins/_grafana_dashboards/tide.jsonnet:710`
- resolution: fallback chain extended to `'((%s) + (%s)) or (%s) or (%s)' % [plain, newSinceWindow, newSinceWindow, plain]` — `newSinceWindow` is now also a standalone fallback term, so groups absent from `plain` are recovered.

### [should-fix] `byName: ''` override did not hide the `or vector(0)` fallback series
- where: `clusters/app.ci/openshift-user-workload-monitoring/mixins/_grafana_dashboards/tide.jsonnet:582`
- resolution: the fallback now gives the zero-series an explicit non-empty label instead of relying on an empty legend match: `'(%s) > 0 or label_replace(vector(0), "org_shard", "—", "", "")' % counts`, with `legendFormat='{{org_shard}}'` rendering it as `—`. The `byName: ''` matcher approach is gone entirely.

### [nit] "sustained 4h" gate was looser than the description claimed
- where: `clusters/app.ci/openshift-user-workload-monitoring/mixins/_grafana_dashboards/tide.jsonnet:1078`
- resolution: threshold tightened from `>= 42` to `>= 47` (of 49 `[4h:5m]` subquery points), tolerating at most ~10 minutes of missing data — now consistent with the panel's "no gaps longer than ~10m" description. Not confirmed whether this was a deliberate fix or incidental; worth asking.

### [nit] dead locals `graphPanel` / `legendConfig`
- where: previously `clusters/app.ci/openshift-user-workload-monitoring/mixins/_grafana_dashboards/tide.jsonnet:4,10`
- resolution: both locals are gone from the file entirely (removed in this same commit, alongside a large unrelated addition: a `collapseRowsExcept` row-collapsing post-processor and a new `statusHistoryPanel` builder — both new surface area, not covered by the original review, but reviewed here and found sound).

## Checked
- Diff between previously-reviewed `034c8710ab7` and merged `beae161108e`: net +151 lines in `tide.jsonnet` (240 insertions / 89 deletions), old head not an ancestor of new (branch was rewritten before merge).
- All four original findings individually re-verified against the merged content via `git show beae161108e:...` (not just the automated re-review's say-so) — see Resolved section above.
- New `collapseRowsExcept` helper: index arithmetic for slicing panels under collapsed rows is correct per its own inline reasoning; not independently re-derived from scratch but the logic (`nextRowAfter`/`rowOwning`/`isCollapsedRow`) is internally consistent.
- New `statusHistoryPanel` builder and `queryDurationHistoryPanel`'s p95/p99 stacked-band technique — read and plausible, no issues found.
- `prsReturnedHistoryPanel`'s `> 0` guard confirmed present and is the correct reference pattern the sibling panel is missing.
- PR merge state: merged 2026-08-07T20:41:13Z by openshift-merge-bot; approvals from hector-vido (`/lgtm`) and author self-approval; all Prow tests passed.

## Open questions
- Was the `queryDurationBucketHistoryPanel` NaN-on-zero-total case (no `> 0` guard) noticed, or did `prsReturnedHistoryPanel`'s guard just not get copied over when this panel was added?
- Was the `>= 42` -> `>= 47` sustained-pool threshold change in this same commit deliberate, or a side effect of some other adjustment?
- Since this already merged, is a follow-up PR wanted for the `queryDurationBucketHistoryPanel` NaN guard, or is it low-priority enough to bundle with other dashboard tweaks?
