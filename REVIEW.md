---
pr: openshift/release#80941
title: "Fix empty Slack summary in payload-agent-analyze notifications"
head_sha: 0a18ae35287797ba6e17010f660dd396fa400722
base: main
reviewed_at: 2026-06-23T20:44:33Z
verdict: approve
---

## Summary

One-line fix: pre-filter `agentic-ci --no-streaming` stdout with `grep -E '^\{'` before
piping to `jq`, so non-JSON header lines (e.g. `▶ Backend: local`) are stripped and the
`{"type":"result"}` record is actually reached. No findings survived verification.

## Findings

None.

## Checked

- `set -o pipefail` is active; grep exit-1 (no matches) propagates through the pipeline
  but is caught cleanly by `|| SUMMARY=""`.
- `head -1` SIGPIPE behavior: pre-existing in the old code, same fallback applies.
- `grep -E '^\{'`: in GNU ERE `\{` is a literal `{`; pattern is correct.
- Edge case: a non-JSON line starting with `{` would reach `jq`, which would error; `2>/dev/null` suppresses it and `|| SUMMARY=""` is the final fallback.
- `SLACK_LOG` is a local `mktemp` file removed immediately after extraction; no cross-file impact.
- No credentials or sensitive data touched; no `set -x` tracing change; CLAUDE.md security conventions not violated.

## Open questions

None.
