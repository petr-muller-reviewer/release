---
pr: openshift/release#81478
title: "step-registry: warn when individual TEST_SKIPS patterns match no tests"
head_sha: b6e707255d78119415fae39fc3c4d4e580080df7
base: main
reviewed_at: 2026-07-29T16:12:33Z
verdict: approve
---

## Summary

Adds a diagnostic warning to 9 step-registry `*-commands.sh` scripts + 1 chain (`hypershift-conformance-chain.yaml`). After computing the dry-run test list and applying `TEST_SKIPS`, each script now splits `TEST_SKIPS` on the escaped `\|` (top-level OR separator) and checks that every individual alternative matches ≥1 test, warning on zero-match alternatives (stale/renamed/typo'd skips). Existing hard-failure behavior when the *whole* filter matches nothing is unchanged. Also renames "Skipping tests:" → "Tests to be skipped:" (cosmetic, that list is pre-filter tests still selected to run).

## Findings

### [should-fix] whitespace around `\|` not normalized in 7 of 9 touched files
- where: `ci-operator/step-registry/openshift/e2e/test/openshift-e2e-test-commands.sh:337-352` (same pattern in `baremetalds-e2e-test-commands.sh`, `single-node-e2e-test-commands.sh`, both `olm-test` variants, `storage-run-csi-hypershift-commands.sh`, `openshift-image-based-upgrade-e2e-commands.sh`)
- concern: `hypershift-conformance-chain.yaml` and `rosa-aws-sts-conformance-test-commands.sh` already strip whitespace around `\|` before use (pre-existing: `sed 's/ *\\|/\\|/g; s/\\| */\\|/g'`), presumably added after being bitten by YAML folded-scalar (`>-`) formatting injecting stray spaces. The other 7 scripts lack this normalization. If any config sets `TEST_SKIPS` via a YAML folded block with a line break at each `\|`, the resulting alternatives after the fold gain a leading space (`" pattern2"`), which becomes part of the regex passed to `grep` in the new per-pattern check — producing a false-positive "matched 0 tests" warning. Should confirm no in-repo config feeds these 7 scripts via that style, or apply the same trim uniformly.
- excerpt: |
    echo "${TEST_SKIPS}" | sed 's/\\|/\n/g' | while IFS= read -r pattern; do
        [[ -z "${pattern}" ]] && continue
        echo "${TESTS}" | grep "${pattern}" > /dev/null 2>&1 ||
            echo "Warning: TEST_SKIPS pattern matched 0 tests (test renamed/removed or regex invalid): ${pattern}"
    done

### [nit] duplicated block across 9 files
- where: all touched `*-commands.sh` files
- concern: same ~7-line block copy-pasted with only quoting/escaping differences (dictated by each file's context, e.g. double-escaped `\\\\|`/`\\n` in `openshift-image-based-upgrade-e2e-commands.sh` due to heredoc interpolation). Consistent with existing repo convention (no shared bash lib across step-registry scripts) so not blocking, but any future fix (e.g. the whitespace issue above) needs to be applied 9 times.

### [question] `TEST_SKIPS_SPECIFIC` not covered by the new warning
- where: `ci-operator/step-registry/hypershift/conformance/hypershift-conformance-chain.yaml:230-238`
- concern: when `TEST_INCLUDES` is set, filtering also uses a derived `TEST_SKIPS_SPECIFIC` var, but the new warning loop only checks `TEST_SKIPS`. Likely fine since `TEST_SKIPS_SPECIFIC` is just `TEST_SKIPS` with the trailing `\[Suite:...\]` clause stripped (same alternatives, minus one), but worth author confirmation it's intentional.

## Checked
- Splitting logic correctly handles the last alternative (no trailing-newline drop: `echo` always appends the final newline the while-loop needs).
- Each loop iteration's `grep ... || echo "Warning..."` always exits 0, so it doesn't break surrounding `&&`-chains or trip `set -e`/`pipefail`.
- No secrets/tracing exposure introduced.
- Purely additive/observational change (only adds warnings); existing hard-failure path when the full filter matches nothing is untouched.
- PR body includes real rehearsal-job output showing the warning firing correctly and catching an actual stale skip pattern on `rosa-aws-sts-conformance-test` and `hypershift-conformance` jobs.
- `rehearsals-ack` label present.

## Open questions
- Have you checked whether any config feeding the 7 non-normalized scripts sets `TEST_SKIPS` via a YAML folded scalar (`>-`) with line breaks at `\|`? That would trigger false-positive warnings from leading/trailing whitespace in split patterns.
- Is skipping the `TEST_SKIPS_SPECIFIC` check in the hypershift chain intentional, or should it get the same per-pattern warning?
