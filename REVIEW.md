---
pr: openshift/release#83149
title: "TRT-2618: resource watch env var support"
head_sha: 6449ad8dec2effcb94d9875b5eb8cf7529ea3f75
base: main
reviewed_at: 2026-08-12T11:24:57Z
verdict: request-changes
---

## What this PR does
- Splits the previously-monolithic `observers-resource-watch` observer behavior into two independently gated pieces: `run-resourcewatch` (data collection) and `run-monitor` (disruption/invariant test execution).
- Adds `RESOURCE_MONITOR_ENABLED` (default `"false"`) to gate `run-monitor`, and `RESOURCE_EVENT_COLLECTION_ENABLED` (default `"false"`) to gate a new `--enable-events` flag on `run-resourcewatch`.
- Previously `run-monitor` always ran whenever the observer was enabled (`RESOURCE_WATCH_ENABLED: "true"`); now it only runs if the new `RESOURCE_MONITOR_ENABLED` flag is also set.
- Updates `nightly-5.1.yaml`'s `e2e-gcp-ovn-rt` job to set both new flags to `"true"`, preserving its existing run-monitor behavior.
- Does NOT update `nightly-5.0.yaml`'s or `nightly-4.22.yaml`'s byte-identical `e2e-gcp-ovn-rt` jobs, which only get `RESOURCE_EVENT_COLLECTION_ENABLED` added (5.0) or nothing at all (4.22) — neither gets `RESOURCE_MONITOR_ENABLED`.

## Findings

### [blocking] run-monitor silently disabled for nightly-5.0 and nightly-4.22 e2e-gcp-ovn-rt jobs
- where: `ci-operator/step-registry/observers/resource-watch/observers-resource-watch-commands.sh:45-48`, `ci-operator/config/openshift/release/openshift-release-main__nightly-5.0.yaml:1654-1657`, `ci-operator/config/openshift/release/openshift-release-main__nightly-4.22.yaml:1521-1524`
- concern: `run-monitor` (disruption/invariant tests, `run-monitor.log` artifacts) now only executes when `RESOURCE_MONITOR_ENABLED == "true"`, defaulting to `"false"`. Both nightly-5.0 and nightly-4.22 already have `RESOURCE_WATCH_ENABLED: "true"` on the near-identical `e2e-gcp-ovn-rt` job (which relied on the old unconditional behavior) but this PR only adds `RESOURCE_MONITOR_ENABLED: "true"` to the 5.1 copy of that job. After merge, 5.0 and 4.22 silently lose disruption/invariant coverage and `run-monitor` artifacts on this periodic while 5.1 keeps working — with no comment or commit rationale suggesting this divergence is intentional. Looks like a copy/paste omission across the three near-duplicate job definitions.
- excerpt: |
    # nightly-5.0.yaml (unchanged behavior would require RESOURCE_MONITOR_ENABLED too)
    env:
      COMPUTE_NODE_TYPE: n2-standard-8
      RESOURCE_EVENT_COLLECTION_ENABLED: "true"
      RESOURCE_WATCH_ENABLED: "true"
      RT_ENABLED: "true"

    # nightly-4.22.yaml (not touched by this PR at all)
    env:
      COMPUTE_NODE_TYPE: n2-standard-8
      RESOURCE_WATCH_ENABLED: "true"
      RT_ENABLED: "true"

    # nightly-5.1.yaml (correctly updated)
    env:
      COMPUTE_NODE_TYPE: n2-standard-8
      RESOURCE_EVENT_COLLECTION_ENABLED: "true"
      RESOURCE_MONITOR_ENABLED: "true"
      RESOURCE_WATCH_ENABLED: "true"
      RT_ENABLED: "true"

## Checked
- `observers-resource-watch-commands.sh` diff logic: `EVENTS_FLAG`/`RESOURCE_MONITOR_ENABLED` gating is correctly implemented with `${VAR:-false}` defaults and shell conditionals; `wait` still waits on both backgrounded processes (whichever started).
- `observers-resource-watch-observer.yaml` new parameter docs read clearly and match the script behavior.
- No other repo-wide consumers of `RESOURCE_WATCH_ENABLED: "true"` besides the three `e2e-gcp-ovn-rt` jobs in nightly-4.22/5.0/5.1.

## Open questions
- Is losing `run-monitor` coverage on nightly-4.22 and nightly-5.0's `e2e-gcp-ovn-rt` jobs intentional (e.g. these releases are being deprecated/frozen), or should `RESOURCE_MONITOR_ENABLED: "true"` be added there too to preserve current behavior?
