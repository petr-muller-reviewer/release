---
pr: openshift/release#86297
title: "Add a Boskos-Hypershift SHIP Status component"
head_sha: a569c4c7db84061841bf1035488336bb3e53f819
base: main
reviewed_at: 2026-10-01T12:38:52Z
verdict: approve
---

# Review

## Verdict

Approve.

The new SHIP Status component correctly separates HyperShift AWS and AKS quota-pool availability from the existing Boskos component. The monitor queries, component/subcomponent identities, owner, and dashboard bindings all match the established patterns and the declared goal.

## What this PR does

- Adds `boskos-hypershift` component-monitor entries for the AWS and AKS HyperShift Boskos resource pools.
- Reports a `CapacityExhausted` condition when either pool has no free resource for 30 minutes.
- Adds the corresponding Boskos-Hypershift dashboard component and cloud-provider subcomponents.
- Attributes ownership of the component to TRT while retaining the component monitor service account as an owner.

## Findings

No findings.

## Checked

- The resource types match the configured Boskos pools in `core-services/prow/02_config/_boskos.yaml` and the generator source.
- The added Prometheus monitor shape and timing match the adjacent Boskos quota-pool monitors.
- Dashboard subcomponent names slugify to the component-monitor subcomponent slugs (`AWS` to `aws`, `AKS` to `aks`).
- `yq` parses both modified YAML files.
- `git diff --check HEAD^...HEAD` passes.
- `make check-core` passes.

## Open questions

None.
