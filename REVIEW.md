---
pr: openshift/release#79922
title: "Improve the payload agent"
head_sha: 3fadd125194c2f233da6288961f60de59db781a5
base: main
reviewed_at: 2026-06-03T14:41:56Z
verdict: approve
---

## Findings

### [should-fix] SNAPSHOT_DATA_DIR silently becomes `.` when summary.json is missing
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:204`
- concern: If `find` returns nothing, `dirname ""` yields `.`, and Claude is invoked with `--snapshot-dir .` producing garbage analysis with no error signal.
- excerpt: |
    SNAPSHOT_DATA_DIR=$(dirname "$(find "${SNAPSHOT_DIR}" -name summary.json -print -quit)")

### [nit] Hardcoded validator paths fail with confusing error
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:249-250`
- concern: If the ai-helpers image is out of sync and validators don't exist, `python3` fails with file-not-found, treated as validation failure. The final error says "structured outputs still invalid" rather than "validator script missing". A `[[ -f ]]` pre-check would clarify.
- excerpt: |
    VALIDATE_YAML="/opt/ai-helpers/plugins/ci/skills/payload-results-yaml/scripts/validate.py"
    VALIDATE_JSON="/opt/ai-helpers/plugins/ci/skills/payload-autodl-json/scripts/validate.py"

### [nit] No retry escalation for API poll failures
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:79-85`
- concern: `curl -sf ... || true` silently retries on any failure with no counter or escalation. If the API is permanently down, this loops for 10 hours printing warnings. Acceptable for a polling loop but could benefit from a consecutive-failure counter that exits after N attempts.
- excerpt: |
    RELEASE_JSON=$(curl -sf "${API_URL}" || true)
    if [[ -z "${RELEASE_JSON}" ]]; then
        echo "  Warning: Failed to fetch release API. Retrying next poll..."

## Checked
- Jira credential and env var removal is complete and consistent across commands.sh and ref.yaml
- PHASE_ANALYSIS_DURATION is computed after the validation retry loop (line 292), correctly including retry time
- JUnit TOTAL_DURATION and PHASE_COUNT arithmetic is correct in all code paths (timeout vs no-timeout)
- Snapshot tarball is archived to ARTIFACT_DIR for debugging
- PHASE_NUDGE_DURATION is always initialized (line 246) so TOTAL_DURATION addition is safe
- Credential switch from hypershift-team-claude-prow to sa-claude-openshift-ci with matching GOOGLE_APPLICATION_CREDENTIALS path update
- Dependency PR openshift-eng/ai-helpers#511 is merged
- "Agent:" to "Model:" Slack message change is consistent in both locations

## Open questions
- Is there any monitoring or alerting for the snapshot step failing? If `payload_snapshot.py` errors out the script exits, but is that surfaced anywhere beyond the Prow job failure?
- The validation retry invokes Claude with `--max-turns 10` and 600s timeout — has this been sufficient in rehearsals to regenerate the outputs?
