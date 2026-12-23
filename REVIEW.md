---
pr: openshift/release#90922
title: "tide: use complement query preset"
head_sha: ce48f34fefae4a540c5d78a9a3ed4561fba38bae
base: main
reviewed_at: 2026-12-23T14:28:57Z
verdict: approve
---

# Review

## Verdict

Approve with one cleanup nit.

The preset preserves the dedicated merge criteria for current branches except where the PR explicitly changes policy. The two parallel approval paths still qualify on the remaining complement branches. The stricter approval requirements for Bond CNI and CoreDNS and the removal of legacy branch coverage match the stated intent.

## What this PR does

- Moves the fallback Tide query to `ocp-branch-complement` for 163 more payload repositories, bringing usage to 164 of 165.
- Requires `approved` and `lgtm` with the shared blockers on complement branches and consolidates the previous Jira and QE approval paths.
- Excludes `release-5.2` and `release-5.3` from the complement and retires the specified legacy coverage.
- Retains the live branch exclusions for Installer, Machine Config Operator, Thanos, and etcd, and keeps HyperShift's area label requirement.
- Adds complement coverage for future OpenStack Resource Controller branches.

## Findings

### [nit] Remove overlapping selectors for obsolete branch names

- where: `core-services/prow/02_config/openshift/api/_prowconfig.yaml:15-27`
- concern: The complement now matches `feature-es6x`, so a PR to that branch could satisfy Tide through the preset even though the adjacent dedicated query still requires backport validation. Across eight fragments, the overlapping names are `feature-es6x` or `fcos`, and none exists in the repository where the overlap occurs. Remove those names from the dedicated queries to make the policy clear if a branch with one of those names is created later.
- excerpt: |
    - presets:
      - ocp-branch-complement
      repos:
      - openshift/api
    - includedBranches:
      - fcos
      - feature-es6x
      - release-3.11
      labels:
      - approved
      - lgtm
      missingLabels:
      - backports/unvalidated-commits

## Checked

### Standards

- The shared preset and the inline repository exceptions follow the Prow fragment layout and the previous [development](https://github.com/openshift/release/pull/90608), [incoming GA](https://github.com/openshift/release/pull/90773), and [backport](https://github.com/openshift/release/pull/90849) migrations. No documented standards violations found.
- Product branch names are maintained independently in the complement exclusions and the product presets. Adding a branch to a product preset also requires checking that the complement excludes it. The new `release-5.3` exclusion follows this convention.

### Spec

- Compared the PR to merge base `f402c798a1055f8746bcb790adfd8751ddefcf4c` using the list union semantics from the [deployed Prow version](https://github.com/kubernetes-sigs/prow/blob/2682b4527/pkg/config/tide_query.go#L116-L154). The count is 164 complement users among the 165 repositories on the development preset. Kubernetes retains its own queries and backport validation blocker.
- The branch check covered 162 repositories whose old complements were replaced. Outside `release-5.2` and `release-5.3`, the live refs whose branch coverage changes are the 20 legacy release refs, CoreDNS `release-3.11`, and etcd `openshift-4.0`, `openshift-5.0`, and `openshift-5.1`. None had an open PR when checked.
- The existing rules for the Installer and Machine Config Operator `fcos` branches and Thanos `release-coo-1.5` remain isolated from the preset. HyperShift keeps `do-not-merge/needs-area`. etcd keeps dedicated coverage where configured, and its suffixed branches such as `openshift-4.21-etcd-3.6` still match the complement.
- The migration commit explicitly adds complement coverage for etcd's `openshift-5.0` and `openshift-5.1` aliases. The product moved to the `release-*` names, and `openshift-5.0` still received a maintenance backport in September. [Branch naming migration](https://github.com/openshift/release/pull/78495) · [September backport](https://github.com/openshift/etcd/pull/416)
- Checked the current OpenStack Resource Controller branch list against the resolved queries. All current branches retain their prior coverage, including the dedicated `release-5.2` query. The new complement covers future branches outside the preset exclusions.
- GitHub reports success for [Prow config](https://prow.ci.openshift.org/view/gs/test-platform-results-public/pr-logs/pull/openshift_release/90922/pull-ci-openshift-release-main-prow-config/2135740247521103872) and [Tide automation](https://prow.ci.openshift.org/view/gs/test-platform-results-public/pr-logs/pull/openshift_release/90922/pull-ci-openshift-release-check-gh-automation-tide/2135740247164588032) on the reviewed head. Local review used static comparison and GitHub branch metadata.

## Open questions

None.
