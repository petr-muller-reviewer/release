---
pr: openshift/release#80680
title: "Migrate payload agent to agentic-ci local backend"
head_sha: 2812cb2c30fc6902ad749a87ff434d45b1074594
base: main
reviewed_at: 2026-06-23T16:53:43Z
verdict: needs-discussion
---

## Findings

### [should-fix] Slack jq parse likely always returns empty
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:579`
- concern: The old call used `--output-format stream-json` to guarantee `{"type":"result","result":"..."}` JSON lines that the downstream `jq -r 'select(.type == "result") | .result // empty'` expression requires. The new `agentic_ci --no-streaming` call omits any `--output-format` flag entirely; if `agentic-ci --no-streaming` emits plain text rather than stream-json, `jq` returns nothing, `SUMMARY` is always `""`, and every Slack notification silently reads "No summary available." No error is raised.
- excerpt: |
    agentic_ci --no-streaming \
        "Write a very brief summary..." \
        --continue \
        --max-turns 5 \
        > "${SLACK_LOG}" 2>&1 || true
    SUMMARY=$(jq -r 'select(.type == "result") | .result // empty' "${SLACK_LOG}" 2>/dev/null | head -1) || SUMMARY=""

### [should-fix] --continue may silently start fresh sessions if agentic-ci#128 not deployed
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:428,471,577`
- concern: The removed `export CLAUDE_CODE_ENTRYPOINT=sdk-cli` was a workaround for claude-code#42376: sessions started with `-p` get tagged `sessionKind: cli`, causing `--continue` to silently find no matching session and start a fresh empty one instead of erroring. The PR claims agentic-ci sets this internally, but only if `opendatahub-io/agentic-ci#128` is deployed in the container image. If not, all three `--continue` invocations (timeout nudge, validation retry, Slack summary) run against blank sessions and produce no output. Claude exits 0 either way — no signal.
- excerpt: |
    -# Workaround: --continue + -p is broken (anthropics/claude-code#42376).
    -# Sessions created by -p get sessionKind tagged and are filtered from --continue lookup.
    -# Setting CLAUDE_CODE_ENTRYPOINT=-sdk-cli prevents the sessionKind tag from being set.
    -export CLAUDE_CODE_ENTRYPOINT=sdk-cli

### [nit] OTEL data lost when timeout kills agentic-ci
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:399-402`
- concern: When `timeout 3600` sends SIGTERM to `agentic-ci`, the per-invocation OTEL collector subprocess may not flush `claude-otel.jsonl` before termination. The collection loop runs after the process dies and may append nothing. The main analysis run is the one most likely to time out and also the most expensive one — its cost/token metrics are the ones most likely to go missing.

### [nit] OTEL glob hardcodes agentic-ci internal temp-dir naming
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:399`
- concern: `for f in /tmp/agentic-ci-run.*/claude-otel.jsonl` couples this script to an undocumented internal convention of the `agentic-ci` binary. If agentic-ci changes its temp-dir scheme, telemetry silently disappears with no diagnostic.
- excerpt: |
    for f in /tmp/agentic-ci-run.*/claude-otel.jsonl; do
        [ -f "$f" ] && cat "$f" >> "${OTEL_LOG}"
    done

## Checked
- `local rc=$?` correctly captures exit code: bash evaluates `$?` before `local` runs; `return $rc` uses the variable value, not `$?`. Safe.
- `rm -rf /tmp/agentic-ci-run.*` with no matches: `-f` flag suppresses errors for non-existent paths. Safe.
- `cat` failure in OTEL loop under `set -euo pipefail`: all call sites use `||`, which suppresses `set -e` throughout the function body. `return $rc` is always reached.
- `"${agentic_args[@]+"${agentic_args[@]}"}"`  empty-array guard: correct pattern for `set -u`.
- `--continue` and `--max-turns` flags: correctly land after `--` in the agentic-ci command via `"$@"`.
- `--stream-log` removal from `extract_metrics.py`: the old condition was `[[ -f "${CLAUDE_OUTPUT_LOG:-}" ]]`; since `CLAUDE_OUTPUT_LOG` is no longer exported, the flag would never have been passed anyway. No regression.

## Open questions
- Does `agentic-ci --no-streaming` emit `{"type":"result","result":"..."}` JSON lines, or plain text? The test plan says to verify this, but the code currently has no fallback if it doesn't.
- Is `opendatahub-io/agentic-ci#128` merged and available in `claude-ai-helpers:latest` at the time this lands? The test plan item #1 only checks that `agentic-ci` is present, not which version.
