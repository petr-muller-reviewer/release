---
pr: openshift/release#89055
title: "OCPBUGS-142026: Fix local step-registry validation target"
head_sha: a015acc8f275440d1177a9ec00de76108b1e5ad6
base: main
reviewed_at: 2026-11-20T09:48:54Z
verdict: approve
---

# Review

## Verdict

Approve - the target now runs the same checker as the `ci-operator-config` presubmit, fixing both the removed `--prow-config` flag and the cluster-config requirement.

The Makefile change is the minimal functional fix: `validate-step-registry` delegates to the existing `ci-operator-checkconfig` recipe, which passes the same config, registry, cluster-profile, and cluster-claim-owner inputs as the presubmit. The remaining changes are documentation updates that match how `make update`, `make jobs`, `make checkconfig`, and the presubmits actually behave. Only wording nits remain.

## What this PR does

- Replaces the broken configresolver invocation in `validate-step-registry` with a dependency on `ci-operator-checkconfig`.
- Documents that local step-registry validation is repo-wide, includes cluster profiles and claim owners, and does not replace the in-cluster configresolver presubmit.
- Splits contributor guidance into registry-only (`make registry-metadata` + `make validate-step-registry`) and config-wired (`make update` + `make checkconfig`) paths.
- Clarifies that `make update`/`make jobs` run `ci-operator-checkconfig`, while Prow's `make checkconfig` is a separate check.
- Removes the optional configresolver `--validate-only` instructions from the add-step skill.

## Findings

### [nit] "requires in-cluster config" is slightly imprecise

- where: `Makefile:179-182`
- concern: `configresolver --validate-only` calls `util.LoadClusterConfig()`, which honors `KUBECONFIG` and only falls back to in-cluster config, so it needs a loadable kubeconfig rather than strictly in-cluster credentials. The chosen fix is still the right one; consider "...requires a loadable kubeconfig (in-cluster or via KUBECONFIG)".
- excerpt: |
    # configresolver rejects the old --prow-config flag. Its --validate-only path
    # also requires in-cluster config, so use ci-operator-checkconfig locally.
    validate-step-registry: ci-operator-checkconfig

### [nit] "checks in-cluster access" overstates what configresolver does

- where: `ci-operator/config/openshift/sandboxed-containers-operator/AGENTS.md:211-215`
- concern: The `--validate-only` path loads the in-cluster config and constructs a client but makes no API call, so it does not verify access. "Loads in-cluster config" or "requires a service account" would be accurate.
- excerpt: |
    The in-cluster
    `ci/prow/ci-operator-registry` job runs configresolver with a service account; it
    loads the config and registry and checks in-cluster access, then exits before
    integrated image-stream lookup.

### [nit] Optional commands still appear in the main validation block

- where: `hack/claude-agent-eval/README.md:355-358`
- concern: The comment says the repo-wide checks are optional and not needed for eval-only Python edits, but the commands remain in the same code block as required steps, and `make registry-metadata` writes files rather than checking them. Consider separating them under an explicit "only if touching registry/config" note.
- excerpt: |
    # Optional repo-wide metadata and ci-operator config/registry checks
    # (not needed for eval-only Python edits).
    make registry-metadata
    make validate-step-registry

## Checked

- `make -n validate-step-registry` resolves to the full `ci-operator-checkconfig` command with config, registry, cluster-profile, and cluster-claim-owner paths.
- `ci-operator-checkconfig` source validates registry refs, cluster profiles, cluster claim owners, and the static `defaults.FromConfigStatic` graph; it does not execute test steps.
- The `ci-operator-config` presubmit runs the same binary and arguments; the `ci-operator-registry` presubmit still runs configresolver `--validate-only` with a service account.
- `configresolver` no longer defines `--prow-config`, and its `--validate-only` path calls `util.LoadClusterConfig()` before exiting, confirming the old target was broken as described.
- The `ci/prow/step-registry-metadata` presubmit exists and checks generated metadata freshness via `hack/validate-registry-metadata.sh`.
- `CLAUDE.md` is a symlink to `AGENTS.md`, so the root guidance update propagates automatically; `.claude/skills/*` entries are symlinks to the updated `.agents/skills/*` content.
- All PR checks passed, including `ci-operator-config`, `ci-operator-registry`, `step-registry-metadata`, and `generated-config`.

## Open questions

- None blocking. Would you prefer the Makefile comment to say "loadable kubeconfig" instead of "in-cluster config"?
