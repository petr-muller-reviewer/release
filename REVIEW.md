---
pr: openshift/release#80219
title: "TRT-2611: Generate autodl JSON for accepted payloads"
head_sha: d36861f271a8a95486c93b6122218ebe83d7b444
base: main
reviewed_at: 2026-06-16T14:27:43Z
verdict: approve
---

## Summary

Adds a deterministic `generate_accepted_autodl()` bash function to the payload agent script that writes `payload_triage`-schema-conformant autodl JSON for accepted payloads via `jq`. Previously only rejected payloads (after Claude analysis) produced an autodl record; accepted payloads left no analytics trace.

Called from both early-exit paths:
- Line 206: all blocking jobs succeeded (`FAILED == 0`)
- Line 225: release controller reports terminal `Accepted` phase after grace period

## Findings

### [should-fix] No runtime validation of generated autodl JSON
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:127`
- concern: The rejected-payload path validates its autodl JSON via `validate.py` (lines 332-373). The accepted-payload path writes the file and exits without validation. A quick `python3 "${VALIDATE_JSON}" "${autodl_file}"` call after writing would catch schema drift and match the rigor of the rejected path.
- excerpt: |
    }' > "${autodl_file}"
    echo "Generated autodl JSON: ${autodl_file}"

### [nit] Explicit argument redundant with default
- where: `ci-operator/step-registry/openshift/claude/payload/agent/openshift-claude-payload-agent-commands.sh:206,225`
- concern: Both call sites pass `"Accepted"` explicitly, which is already the default value of the `phase` parameter (line 54). Not wrong, but the default serves no purpose since no other value is ever passed.
- excerpt: |
    generate_accepted_autodl "Accepted"

## Checked

- `TOTAL` and `FAILED` variables are in scope at both call sites (set at lines 168-170 in the same loop iteration)
- Second call site correctly guarded inside `elif [[ "${PHASE}" == "Accepted" ]]` (line 223), not reachable for `Rejected` phase
- Hardcoded `"amd64"` architecture consistent with existing `amd64.ocp.releases.ci.openshift.org` base URL (line 43)
- `jq` already a dependency (used extensively in polling loop lines 167-173 and Slack notification)
- Schema fields and types match canonical `payload_triage` BigQuery schema
- Int64 fields represented as strings in JSON rows, consistent with BQ ingestion format
- `originating_payload_tag` set to `$payload_tag` — correct semantics for accepted payloads
- No credential leakage risk — function only uses non-sensitive metadata variables

## Open questions

- Would it be worth adding `python3 "${VALIDATE_JSON}" "${autodl_file}"` after generation to catch future schema drift? The `VALIDATE_JSON` variable is defined later in the script (line 333), so the function would need the path passed in or the variable defined earlier.
