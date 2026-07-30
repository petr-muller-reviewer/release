---
pr: openshift/release#82520
title: "TRT-2692: Add jira-solver eval benchmark workflow"
head_sha: 234f309332eb24cd49e4b201b053ba81296fd135
base: main
reviewed_at: 2026-07-30T22:55:06Z
verdict: request-changes
---

## Summary

Adds `openshift-agentic-trt-eval` step-registry workflow (init -> solve -> judge -> cleanup) that
benchmarks the existing `jira-solver` step against historical known-good Jira cases, scoring via
hardcoded checks (branch created, builds, tests pass, PR created) and diff-based similarity
(file/function Jaccard overlap, diff-size ratio). Adds `EVAL_MODE`/`WORKDIR` support to
`jira-solver`'s commands script so it can run per-case against an arbitrary base branch instead
of always `/workspace` + `main`. Adds `agentic-dev` build image and `jira-solver-eval` presubmit
job (`run_if_changed` gated, `nested-podman` capability). PR already carries `rehearsals-ack`.

## Findings

### [should-fix] feature-branch check hardcoded to main/master, doesn't account for eval base branches
- where: `ci-operator/step-registry/openshift/agentic/trt/jira-solver/openshift-agentic-trt-jira-solver-commands.sh:152-156`
- concern: In `EVAL_MODE`, the case's base branch can be anything (not `main`/`master`). If Claude fails to create a new branch and stays on the base branch, this check passes anyway and the script proceeds to `git branch -m` (renaming the base branch) and attempts a PR against the same content via `--base`, likely surfacing as an opaque `gh pr create` error instead of a clear "no branch created" failure. Should also compare `BRANCH_NAME` against the actual base branch (`SHARED_DIR/eval-base-branch`) when in eval mode.
- excerpt: |
    BRANCH_NAME=$(git branch --show-current 2>/dev/null || echo "")
    if [[ -z "${BRANCH_NAME}" || "${BRANCH_NAME}" == "main" || "${BRANCH_NAME}" == "master" ]]; then
        echo "ERROR: Claude did not create a feature branch."
        exit 1
    fi

### [should-fix] partial per-case state lost when solve.sh fails after pushing a branch
- where: `ci-operator/step-registry/openshift/agentic/trt/eval/solve/openshift-agentic-trt-eval-solve-commands.sh:1210-1241` (per-case subshell)
- concern: The subshell inherits `set -o errexit`. If `/opt/scripts/solve.sh` pushes a branch but later fails (e.g. `gh pr create` errors), the subshell aborts before the "copy outputs back to REAL_SHARED_DIR" loop runs, so `claude-branch`/`pr-description.md` already written to the per-case temp SHARED_DIR never reach `eval-judge`. The case is reported `[FAIL]` with no diagnostic trail of what was actually produced (e.g. was a branch pushed at all).
- excerpt: |
    export SHARED_DIR="${CASE_SHARED}"
    export WORKDIR="${CASE_WORKDIR}"
    export EVAL_MODE=true
    /opt/scripts/solve.sh

    # Copy outputs back as flat files for judge/cleanup
    for f in claude-branch pr-number pr-description.md; do

### [question] eval-judge runs make build/make test without the setup script or nested_podman
- where: `ci-operator/step-registry/openshift/agentic/trt/eval/judge/openshift-agentic-trt-eval-judge-commands.sh:692-711`, compare `ci-operator/step-registry/openshift/agentic/trt/eval/judge/openshift-agentic-trt-eval-judge-ref.yaml` vs `.../solve/openshift-agentic-trt-eval-solve-ref.yaml`
- concern: `eval-solve` sources `hack/agentic_setup.sh` (appears to start services via podman, referenced later by `podman logs sippy-postgres`) and has `nested_podman: true`. `eval-judge` has neither, yet runs `make build`/`make test` directly per case. If the target repo's build/test targets need services that setup script provisions, `code_compiles`/`tests_pass` could fail unconditionally for every case regardless of solution quality.
- excerpt: |
    BUILD_LOG="${ARTIFACT_DIR}/${case_name}-build.log"
    echo "  Running: make build..."
    if make build > "${BUILD_LOG}" 2>&1; then

### [nit] tracing toggle in cleanup enables (not restores) xtrace after reading secret
- where: `ci-operator/step-registry/openshift/agentic/trt/eval/cleanup/openshift-agentic-trt-eval-cleanup-commands.sh:295-298`
- concern: Repo convention (per project docs) is to save/disable/restore tracing state around secret reads. This unconditionally turns tracing ON afterward instead of restoring the prior (off) state. Currently harmless since no secrets appear in later traced commands, but is an easy foot-gun if a later edit adds one.
- excerpt: |
    set +x
    GITHUB_TOKEN=$(cat "${SHARED_DIR}/gh-upstream-token" 2>/dev/null || echo "")
    export GITHUB_TOKEN
    set -x

### [nit] initial template clone embeds token directly in URL instead of using credential helper
- where: `ci-operator/step-registry/openshift/agentic/trt/eval/solve/openshift-agentic-trt-eval-solve-commands.sh:1167-1168`, `ci-operator/step-registry/openshift/agentic/trt/eval/judge/openshift-agentic-trt-eval-judge-commands.sh:589-590`
- concern: `jira-solver`'s own script avoids this by using `git init` + a credential helper. These two scripts instead do `git clone https://x-access-token:${TOKEN}@github.com/...`, which exposes the token via process listing (`ps`) during the clone, even though `set -x` isn't enabled. Not a log-leak but inconsistent with the safer pattern used elsewhere in the same PR.
- excerpt: |
    CLONE_TOKEN=$(cat "${SHARED_DIR}/gh-upstream-token")
    git clone "https://x-access-token:${CLONE_TOKEN}@github.com/${UPSTREAM_REPO}.git" "${TEMPLATE_DIR}"

### [nit] yaml_val() is a naive line-oriented parser
- where: `ci-operator/step-registry/openshift/agentic/trt/eval/init/openshift-agentic-trt-eval-init-commands.sh:452`
- concern: `grep "^${1}:" "$2" | cut -d' ' -f2-` will mis-parse if a value ever contains a colon or the file isn't flat `key: value`. Already documented via comment as requiring that format, low risk given it's an internal fixture format, but worth a stronger guard/validation if `input.yaml` authorship widens beyond current maintainers.
- excerpt: |
    # input.yaml must use flat "key: value" format — no nesting, quoting, or indentation
    yaml_val() { grep "^${1}:" "$2" | cut -d' ' -f2-; }

### [question] PR description references a periodic job no longer in the diff
- where: PR description vs `ci-operator/config/openshift/release/openshift-release-main__jira-solver-eval.yaml`
- concern: The description still documents `jira-solver-eval-periodic` (yearly cron), but a later commit on this branch ("remove periodic job") dropped it. The description should be updated before merge so it doesn't mislead reviewers/history.
- excerpt: |
    (PR body) "jira-solver-eval (change-triggered) and jira-solver-eval-periodic (yearly cron)"

## Checked
- FORK_REPO/UPSTREAM_REPO both set to `openshift-trt/sippy-eval` with both GitHub App token outputs mapped to the same installation-id — intentional simplification for the eval repo (single-repo, no distinct fork), confirmed self-consistent (branch push/fetch targets line up).
- `SOLVE_PROMPT` path now suffixed with `$(basename "${WORKDIR}")` to avoid collisions between concurrently-running `solve.sh` instances sharing `/tmp` — correct fix for the new parallel-eval use case.
- `eval-judge`'s per-case loop is sequential (not parallelized), so `${ARTIFACT_DIR}/${case_name}-build.log` etc. don't race.
- Diff-size threshold only fails when ratio is too low (already fixed in a later commit on this branch, matches commit log).
- New job (`jira-solver-eval`) is `always_run: false` + `run_if_changed` gated under `ci-operator/step-registry/openshift/agentic/trt/`, won't run on unrelated PRs.
- OWNERS/metadata/zz_generated_metadata generated consistently for all new step-registry dirs.

## Open questions
- Does the eval repo's `make build`/`make test` depend on services started by `hack/agentic_setup.sh` (podman-based, per the `podman logs sippy-postgres` reference)? If so, how does `eval-judge` — which doesn't run that setup or request `nested_podman` — get a working environment for those targets?
- Is the lost-partial-state-on-failure behavior in `eval-solve` (see should-fix above) acceptable, or should failed cases retain whatever `claude-branch`/`pr-number` was produced before the failure for judge to still report on?
