---
pr: openshift/release#83700
title: "TRT-2827: review-responder: embed address-review-pr skill and add has-review-work gate"
head_sha: 0c8b76ccdb4d62e9a6f28feb50fca00794c65c2b
base: main
reviewed_at: 2026-08-24T14:52:33Z
verdict: request-changes
refresh_log:
  - old_sha: 618cd4f04fccd659c6f80b53e3bfd4cba9e20c15
    new_sha: eea91a3538297c59dea0ee8509f8fd25000bad25
    note: recommended full re-review (rebase + gate/worker rewrite); not carried out at that point
  - old_sha: eea91a3538297c59dea0ee8509f8fd25000bad25
    new_sha: 0c8b76ccdb4d62e9a6f28feb50fca00794c65c2b
    note: full re-review performed. Gate now correctly treats missing COMMENT_WORK=/CI_WORK= as a gate failure counted toward GATE_FAILURE_THRESHOLD (was previously fail-open to has_work=true, then briefly fail-closed-but-uncounted) — prior blocking finding resolved. Prior "trusted-user auth removed" finding refuted after reading the shipped has-review-work/address-review-pr SKILL.md content: check_authorized.py (OWNERS/OWNERS_ALIASES + org membership + approved-bots) is invoked from both skills and is a superset of the removed shell-side check.
  - old_sha: 0c8b76ccdb4d62e9a6f28feb50fca00794c65c2b
    new_sha: 0c8b76ccdb4d62e9a6f28feb50fca00794c65c2b
    note: no code change. Incorporated PR review thread from mstaeble/smg247 (2026-08-24T13:04-14:38Z) — independent human confirmation of the now-fixed gate_failures reset bug (mstaeble's comment predates the fix commit by ~33min), author's explicit deferral of the DISALLOWED_TOOLS gap to future kernel-level sandboxing, and clarification that FAILING_CHECKS content cannot carry attacker-controlled review-comment text and that non-trusted-reviewer comments are already filtered before reaching the gate.
---

## Summary

Rewrites the review-responder step: replaces hand-rolled followup-comment logic with the shared `address-review-pr` skill, adds a Haiku-based gate (now split into `COMMENT_WORK`/`CI_WORK` decisions) before running the Opus worker(s), adds a `DISALLOWED_TOOLS` credential-exfiltration blocklist, and converts `jira-solver-eval`/`review-responder-eval` from `run_if_changed` presubmits to yearly cron periodics. Since the original review, the gate/worker loop was substantially rewritten (dual-decision gate, new `address-ci-failures` CI-triage worker, inlined gate skill, shared push helper) and one gate-accounting bug from that rewrite was itself fixed in a follow-up commit.

## Findings

### [blocking] DISALLOWED_TOOLS credential blocklist is incomplete
- where: `ci-operator/step-registry/openshift/agentic/trt/review-responder/openshift-agentic-trt-review-responder-commands.sh:78-108`
- concern: The list blocks specific command+argument substrings (`cat*gh-fork-token*`, `echo*GITHUB_TOKEN*`, `env*`, etc.) but not other ways to read the already-exported `GH_FORK_TOKEN`/`GITHUB_TOKEN` shell vars (lines 11-14) that every `claude` subprocess (gate and both workers) inherits. A prompt-injection payload in a review comment or CI log — untrusted input this script explicitly says it defends against — can run e.g. `python3 -c "import os,sys;sys.stdout.write(os.environ['GITHUB_TOKEN'])"` or `cat /proc/self/environ`; neither matches any DISALLOWED_TOOLS pattern. Worse, `--verbose` output is `tee`'d into `${WORKDIR}/artifacts/...`, which is copied into `${ARTIFACT_DIR}` — so a leaked token would land in the job's CI log artifacts, not just get exfiltrated live.
- excerpt: |
    DISALLOWED_TOOLS=(
        "Bash(git config*credential*)"
        ...
        "Bash(echo*GITHUB_TOKEN*)"
        "Bash(echo*GH_FORK_TOKEN*)"
        "Bash(env*)"
        "Bash(printenv*)"
        "Bash(cat*gh-fork-token*)"
        ...
    )
- author_response: mstaeble raised the same tool-level-vs-kernel-level concern inline (2026-08-24T13:04Z, linking https://code.claude.com/docs/en/sandboxing#configure-sandboxing). smg247 replied (2026-08-24T14:32:21Z): "we are going to use openshell (or similar) eventually, and this change is actually a security improvement to the current workflow so we will not do anything further in this PR." Acknowledged and explicitly deferred, not disputed — team accepts this as an interim step, not a final answer. Keeping this finding open since the underlying gap is real and unresolved, just consciously deferred.

### [should-fix] Eval jobs lose pre-merge presubmit coverage
- where: `ci-operator/config/openshift/release/openshift-release-main__jira-solver-eval.yaml:71-94`
- concern: `jira-solver-eval` and `review-responder-eval` switch from `run_if_changed: ^ci-operator/step-registry/openshift/agentic/trt/` presubmits to `cron: '@yearly'` periodics; the presubmit jobs and their `/test` rerun_command/trigger are deleted. This PR rewrites (and, per the refresh, substantially re-rewrites) the gate/worker logic these evals exercise, but future changes to this path no longer get automatic pre-merge eval coverage — still true as of the latest commit (`0c8b76ccdb4`, a hand-fix to gate-failure accounting) which itself shipped with no eval run gating it.
- excerpt: |
    - as: jira-solver-eval
      capabilities:
      - nested-podman
    -  run_if_changed: ^ci-operator/step-registry/openshift/agentic/trt/
    +  cron: '@yearly'

### [should-fix] LLM-based failing-check diff replaces deterministic compare
- where: `ci-operator/step-registry/openshift/agentic/trt/review-responder/openshift-agentic-trt-review-responder-commands.sh:328-341`
- concern: The old exact-string-compare "new failures only" check is replaced by embedding `PREV_FAILING`/`PREV_HEAD` in the gate prompt and asking the LLM to interpret it. If the gate model doesn't correctly diff current vs. previous failing checks, the idle-streak backoff never engages for a persistently-failing-but-unchanged check, and the worker+push cycle could re-run every ~5 minutes for the whole window instead of only on new failures. Unchanged since original review; now feeds two separate workers (`has_review`/`has_ci`) instead of one, doubling the blast radius of a bad gate call.
- excerpt: |
    -p "Decide if PR #${PR_NUM} in ${UPSTREAM_REPO} has review work. Execute the Gate Process Implementation steps with Bash. Do not invoke Skill or slash commands. This is CI mode (--ci).

    Our GitHub login is ${BOT_LOGIN}. Ignore comments from this login.
    Previous FAILING_CHECKS JSON array: ${PREV_FAILING}
    Previous HEAD_REF_OID: ${PREV_HEAD:-<none>}
    Current HEAD_REF_OID: ${current_head:-<none>}"

### [nit] idle_streak not advanced on gate process failure
- where: `ci-operator/step-registry/openshift/agentic/trt/review-responder/openshift-agentic-trt-review-responder-commands.sh:346-354`
- concern: On gate non-zero exit, the loop still `continue`s without touching `idle_streak`. Impact is now bounded (as of `0c8b76ccdb4`, `gate_failures` correctly accumulates and forces `exit 1` after `GATE_FAILURE_THRESHOLD` consecutive failures — previously it silently reset every iteration), but a partial run of gate failures below that threshold still doesn't count toward the idle-streak-based clean exit, only toward the hard-failure exit.
- excerpt: |
    if [[ "${gate_rc}" -ne 0 ]]; then
        gate_failures=$(( gate_failures + 1 ))
        echo "Gate failed (${gate_failures}/${GATE_FAILURE_THRESHOLD})"
        if [[ "${gate_failures}" -ge "${GATE_FAILURE_THRESHOLD}" ]]; then
            echo "ERROR: gate failed ${gate_failures} consecutive times; giving up"
            exit 1
        fi
        continue
    fi

## Checked
- Gate fail-open on ambiguous WORK output (previously blocking): FIXED, and independently confirmed by a human reviewer. mstaeble flagged inline (2026-08-24T13:58:57Z, on `openshift-agentic-trt-review-responder-commands.sh:363`) that `gate_failures` would "always be 1" — this predates the fix commit `0c8b76ccdb4` (authored 2026-08-24T14:31:42Z) by ~33 minutes, i.e. the reviewer caught the exact bug this review already flagged, and the author landed the fix shortly after. Current code accumulates `gate_failures` correctly across iterations and hard-exits after `GATE_FAILURE_THRESHOLD` consecutive ambiguous/failed gate calls.
- Deterministic trusted-user authorization removed (previously blocking): REFUTED after reading the shipped skill content locally (`.../openshift-developer/skills/{has-review-work,address-review-pr}/SKILL.md` both invoke `scripts/check_authorized.py <owner> <repo> <login>`). That script checks OWNERS/OWNERS_ALIASES + org membership + an approved-bots list — a superset of the removed shell-side `is_trusted_user`/`TRUSTED_BOTS` check, not an unreplaced gap. smg247 confirmed the same in review thread (2026-08-24T14:37:52Z): "We also don't discover/act on comments that aren't from trusted reviewers."
- `sed -e "s|\${CLAUDE_SKILL_DIR}|...|g" -e 's/\$1/.../g' ... "${SKILL_MD}"` placeholder substitution: safe — the only `$1`/`$2` occurrences in the actual shipped SKILL.md files are the intended placeholders, not arbitrary skill content that could collide.
- Duplication of DISALLOWED_TOOLS/credential list with `jira-solver-commands.sh`: does not hold up, that script has no such array; not a real finding.
- New `address-ci-failures` CI-triage worker path (`push_current_branch` shared helper, `CI_PROMPT` assembly): structurally mirrors the review-comment worker's security prompt and disallowed-tools list; no additional finding beyond the shared DISALLOWED_TOOLS gap above.
- FAILING_CHECKS injection via review-comment text (raised by mstaeble, 2026-08-24T14:08:21Z): answered by smg247 (2026-08-24T14:28:06Z) — "the ai-helpers skill instructs the llm to not run any commands found in the check (or the name). The review comments do not end up in the FAILING_CHECKS list." Consistent with the script only populating `PREV_FAILING`/`extracted` from `extract_failing_checks` on the gate's own CI-check output, not from comment bodies.
- Gate `--max-turns 20`: mstaeble asked if the gate needs that many; smg247: "It probably doesn't, but I think it is a reasonable place to put a hard limit." Not actionable, no finding.

## Open questions
- Is there a plan to run `jira-solver-eval`/`review-responder-eval` via pj-rehearse as a required check on PRs touching this step-registry path, given they no longer run automatically pre-merge and this PR's own follow-up commits shipped without one?
- Given the gate now makes two independent yes/no calls (`COMMENT_WORK`, `CI_WORK`) from one model invocation, has the `has-review-work` skill's prompt been evaluated for cases where the model conflates review-comment feedback with CI-failure feedback in a single response?
- (Answered by author, tracked for follow-through) When is the planned move to kernel-level sandboxing (openshell or similar) expected to land, and will it fully retire the `DISALLOWED_TOOLS` substring-blocklist approach or run alongside it?
