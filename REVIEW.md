---
pr: openshift/release#83221
title: "gather-must-gather: retry camgi download, don't fail gather on it"
head_sha: 5ba9af0b7b011af72bbba175b8ac96c782ef3756
base: main
reviewed_at: 2026-08-11T14:31:42Z
verdict: request-changes
---

## Summary

`installCamgi()` in `gather-must-gather-commands.sh` now retries the camgi
download 3x with backoff and is treated as non-fatal at its call site
(`if installCamgi; then ... else warn ...`). errexit gaps around the
C2S/SC2S proxy source calls are closed correctly (explicit `if ! source ...;
then exit 1; fi` since `source` runs inside the suspended-errexit `if`
condition body). Already went through two CodeRabbit review rounds; the
errexit handling in the current diff is correct.

## Findings

### [should-fix] sibling script has identical unfixed installCamgi
- where: `ci-operator/step-registry/storage/destroy/must-gather-before-destroy/storage-destroy-must-gather-before-destroy-commands.sh:208-233`
- concern: This script has a byte-for-byte-similar `installCamgi` (bare `curl`/`tar`/`sha256sum`, `return 1` on missing proxy scripts) and a bare, non-retrying, fatal call site (`installCamgi` at line 283, no `if`/non-fatal wrapping). The exact bug this PR fixes in `gather-must-gather-commands.sh` (transient DNS blip -> curl exit 6 -> errexit kills the whole step) still exists here, unaddressed.
- excerpt: |
    function installCamgi() {
        CAMGI_VERSION="0.12.0"
        pushd /tmp
        ...
        curl -L -o camgi.tar https://github.com/elmiko/camgi.rs/releases/download/v"$CAMGI_VERSION"/camgi-"$CAMGI_VERSION"-linux-x86_64.tar
        tar xvf camgi.tar
        sha256sum -c camgi.sha256
        echo "camgi version $CAMGI_VERSION downloaded"
        ...
    }
    ...
    installCamgi
    /tmp/camgi "${ARTIFACT_DIR}/must-gather" > "${ARTIFACT_DIR}/must-gather/camgi.html"

### [should-fix] hand-rolled retry loop instead of curl --retry, missing --fail
- where: `ci-operator/step-registry/gather/must-gather/gather-must-gather-commands.sh:280-290`
- concern: Repo precedent for this exact pattern is `curl`'s built-in retry flags, e.g. `hypershift-k8sgpt-commands.sh:14` (`curl --fail --retry 8 --retry-all-errors -sS -L ...`) and `aws-provision-bastionhost-commands.sh:115` (`curl -sSLf --retry 3 --connect-timeout 30 --max-time 60 ...`). The new loop reimplements retry/backoff by hand instead of using `--retry`/`--retry-all-errors`, and critically omits `--fail` (`-f`): on an HTTP error response (e.g. GitHub release URL 404s or is rate-limited), curl exits 0 and writes the error body to `camgi.tar`, so the download "succeeds" and only the pipeline surface (`tar xvf` on non-tar content) catches it — less direct than a curl exit-code failure, and it burns a full attempt+backoff before failing.
- excerpt: |
    local attempt camgi_downloaded=false
    for attempt in 1 2 3; do
      if curl -L --connect-timeout 30 --max-time 60 -o camgi.tar https://github.com/elmiko/camgi.rs/releases/download/v"$CAMGI_VERSION"/camgi-"$CAMGI_VERSION"-linux-x86_64.tar \
        && tar xvf camgi.tar \
        && sha256sum -c camgi.sha256; then
        camgi_downloaded=true
        break
      fi
      echo "WARNING: camgi download attempt ${attempt}/3 failed."
      [ "$attempt" -lt 3 ] && sleep $((5 * attempt))
    done

## Checked
- errexit handling around C2S/SC2S proxy script sourcing (lines 260-275, 298-307): correct — `source` runs inside the suspended-errexit `if` condition, so its own failure is explicitly checked and `exit 1`'d; this is unrelated to the non-fatal camgi behavior and stays fatal as intended.
- call site (`if installCamgi; then ... else ... fi`, lines 374-385) correctly branches on the new non-fatal return, with nested non-fatal handling for camgi report generation and copy failures too.
- retry backoff sequence (5s, 10s) and max-time/connect-timeout values are reasonable, not the core issue.
- confirmed the exact same `installCamgi` duplication pattern exists nowhere else searched besides the storage/destroy script.

## Open questions
- Is the sibling `storage-destroy-must-gather-before-destroy-commands.sh` intentionally out of scope for this PR (e.g. tracked separately), or was the duplication just missed?
- Any reason to prefer the hand-rolled retry loop over `curl --retry --retry-all-errors --fail` given it's the established pattern elsewhere in this repo?
