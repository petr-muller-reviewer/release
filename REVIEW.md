---
pr: openshift/release#80547
title: "TRT-2611: Add OTEL telemetry collection to claude payload agent step"
head_sha: 608b26b9777c11f4691aabdd5f90e2e6b2aed807
base: main
reviewed_at: 2026-06-16T10:28:33Z
verdict: approve
---

## Summary

- Adds OTEL telemetry collection during Claude runs (starts local OTLP collector, captures to `claude-otel.jsonl`)
- Extracts session metrics (cost, tokens, tool usage) from OTEL data via `extract_metrics.py`; saves as BigQuery autodl JSON
- Generates zero-cost stub session metrics for accepted payloads (no Claude invoked)
- Generates autodl JSON deterministically for accepted payloads (previously only rejected payloads got autodl)
- Defers `VALIDATION_FAILED` exit until after JUnit and Slack complete; previously `exit 1` aborted mid-script
- Auto-selects latest rejected nightly when `PAYLOAD_TAG` is unset (prior: hard error)

## Findings

### [nit] EXTRACT_METRICS file-existence check is always true
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:540`
- concern: `[[ -n "${EXTRACT_METRICS}" ]]` checks if the variable is non-empty; it's a hardcoded string assigned four lines earlier and is always non-empty. The intent is clearly to guard against the script not existing — the check should be `[[ -f "${EXTRACT_METRICS}" ]]`. As written, if the prow-agent plugin install fails silently, the script calls `python3` against a missing path and the failure is caught in the else branch rather than skipped cleanly.
- excerpt: |
    EXTRACT_METRICS="/opt/ai-helpers/plugins/prow-agent/scripts/extract_metrics.py"
    ...
    if [[ -n "${EXTRACT_METRICS}" ]] && [[ -f "${OTEL_LOG}" ]]; then

### [nit] OTEL collector PID not cleaned up in EXIT trap
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:327-344,373-376`
- concern: `copy_reports` is registered as the EXIT/TERM/INT trap at line 344, but the OTEL collector is started at line 373 and `COLLECTOR_PID` is not referenced in the trap. If the script exits at line 577 (`exit 1` for missing HTML report), the collector is left running. In a pod this is harmless since the container dies anyway, but the pattern is inconsistent with the careful signal handling elsewhere.
- excerpt: |
    trap copy_reports EXIT TERM INT
    ...
    python3 "${OTEL_COLLECTOR}" --port-file "${OTEL_PORT_FILE}" --log-file "${OTEL_LOG}" &
    COLLECTOR_PID=$!

### [question] Combined CLAUDE_OUTPUT_LOG fed to extract_metrics.py across multiple invocations
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:412,435,482,540-546`
- concern: `CLAUDE_OUTPUT_LOG` is built by appending stream-json output from the main Claude run, the nudge (if timeout), and up to two validation retries. `extract_metrics.py` then receives the entire concatenated file via `--stream-log`. If `extract_metrics.py` aggregates all events across all sessions, cost and token counts will be inflated to include retry invocations. If it only reads the first session, nudge and retry metrics are missed. What is the intended behavior here? Is the extractor session-aware?
- excerpt: |
    timeout 3600 claude ... --verbose 2>&1 | tee "${CLAUDE_OUTPUT_LOG}" || CLAUDE_EXIT=$?
    ...
    timeout 600 claude ... --verbose 2>&1 | tee -a "${ARTIFACT_DIR}/claude-output.log" || NUDGE_EXIT=$?
    ...
    timeout 600 claude ... --verbose 2>&1 | tee -a "${ARTIFACT_DIR}/claude-output.log" || true
    ...
    METRICS_ARGS+=("--stream-log" "${CLAUDE_OUTPUT_LOG}")

### [nit] OTEL_PORT_FILE temp file never removed
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:371`
- concern: `OTEL_PORT_FILE=$(mktemp)` is never deleted. Minor in a container context.
- excerpt: |
    OTEL_PORT_FILE=$(mktemp)

### [nit] Stale PR description
- where: PR body
- concern: Description says "Uses a temporary `CLAUDE_CONFIG_DIR` with `not-stbenjam/ai-helpers` marketplace for testing" but that was already removed in commit `7b246eb` (the prior commit in this branch). The description wasn't updated to reflect the cleanup.

### [nit] kill without quotes
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:534`
- concern: `kill ${COLLECTOR_PID}` is unquoted; should be `kill "${COLLECTOR_PID}"` consistent with `kill -0 "${COLLECTOR_PID}"` at line 379.
- excerpt: |
    kill ${COLLECTOR_PID} 2>/dev/null; wait ${COLLECTOR_PID} 2>/dev/null || true

## Checked

- `generate_accepted_autodl` uses `${TOTAL}` and `${FAILED}` which are both set earlier in each while-loop iteration before either call site; safe under `set -o nounset`
- OTEL collector is NOT started for accepted-payload early-exit paths (they exit before line 373); no dangling PID in those cases
- `--verbose 2>&1 | tee` mixing stderr into the stream-json log is handled correctly by `jq 2>/dev/null` in the Slack summary extraction — non-JSON verbose lines are silently skipped
- Slack summary appends to `CLAUDE_OUTPUT_LOG` AFTER `extract_metrics.py` runs, so it does not contaminate metrics input
- `VALIDATION_FAILED` deferred exit correctly allows JUnit and Slack to complete before the step fails
- OTEL environment variables exported to Claude are all local (`http://127.0.0.1`); no credential or telemetry leakage to external endpoints
- `set +x` pattern for credential loading is unchanged and correct
- `PHASE_GRACE_PERIOD` logic for trusting terminal phase is not affected by this PR

## Open questions

- What does `extract_metrics.py` do when `--stream-log` contains concatenated output from multiple Claude sessions (main + nudge + retries)? Does it aggregate or take only the first?
- Is there a concern about the OTEL collector consuming significant resources during the 1-hour Claude session? The `OTEL_METRIC_EXPORT_INTERVAL=10000` (10s) seems reasonable but worth confirming it doesn't add noticeable latency to Claude's tool calls.
