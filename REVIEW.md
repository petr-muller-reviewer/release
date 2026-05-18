---
pr: openshift/release#79400
title: "payload agent: also proceed when payload reaches terminal state"
head_sha: 77015caebfede888198006e970152f7522e1b082
base: main
reviewed_at: 2026-05-18T15:21:19Z
verdict: approve
---

## Findings

### [should-fix] Rejected with zero failures falls through silently
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:140-156`
- concern: When `PHASE == "Rejected"` and `FAILED == 0` and `PENDING > 0`, neither the `break` nor `exit 0` is taken. The loop falls through to sleep/timeout and polls for up to 10 hours. This can happen if the RC rejects for reasons outside `blockingJobs` (upgrade failure, external override). Should either `break` unconditionally on `Rejected` past grace period, or add an explicit log line explaining why polling continues.
- excerpt: |
    if [[ "${FAILED}" -gt 0 ]]; then
        echo "${FAILED}/${TOTAL} blocking jobs failed. Starting analysis..."
        break
    elif [[ "${PHASE}" == "Accepted" ]]; then
        echo "Payload was accepted. No analysis needed."
        exit 0
    fi

### [nit] PAYLOAD_CREATED=0 trusts terminal phase immediately
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:81,143`
- concern: If the tag format doesn't match (custom/CI tag), `PAYLOAD_CREATED` falls back to `"0"`, making `PAYLOAD_AGE` ~1.7 billion seconds — always past the grace period. Terminal phase is trusted immediately. This is arguably correct behavior but undocumented; a comment would help future readers understand the intentional fallback.
- excerpt: |
    PAYLOAD_CREATED=$(date -u -d "..." +%s 2>/dev/null || echo "0")
    ...
    if [[ "${PAYLOAD_CREATED}" -gt 0 && "${PAYLOAD_AGE}" -lt "${PHASE_GRACE_PERIOD}" ]]; then

## Checked
- Timestamp parsing from payload tag format is correct for documented `X.Y.Z-0.nightly-YYYY-MM-DD-HHMMSS` format
- `grep -oP` (Perl regex) is available on UBI9/RHEL target environment
- Grace period logic correctly prevents trusting early/bogus terminal phases
- `exit 0` on `Accepted` is appropriate (no analysis needed for successful payloads)
- Timeout change (`exit 1` to `break`) correctly proceeds to analysis instead of failing
- Commit separation is clean: terminal-phase shortcut vs timeout-to-break are independent concerns
- `PHASE_WAIT_START` (line 83) is still used at line 170 for JUnit duration tracking
- Poll logging now includes phase and job counts — good observability improvement
- `|| echo "0"` fallback on date parsing is clean error handling

## Open questions
- Should `Rejected` past grace period always break into analysis, regardless of whether `FAILED > 0`? The RC has made its decision; waiting further seems unlikely to help.
