---
pr: openshift/release#84646
title: "OCPBUGS-115138: Gather GCP LB artifacts"
head_sha: c0a5462dabaa4b7606a1426c3ddb5ccc9cf3d1fa
base: main
reviewed_at: 2026-09-10T11:58:29Z
verdict: request-changes
---

# Review

## What this PR does

- Adds a best-effort GCP load-balancer gather step backed by the UPI installer image.
- Collects cluster-prefixed forwarding rules, target pools, backend services, health checks, firewall rules, and TCP proxies before deprovisioning.
- Writes each command result (or a JSON error object) beneath `ARTIFACT_DIR/gcp-load-balancer`.
- Adds the step to the shared `ipi-gcp-post` chain, after console gathering and before deprovisioning.

## Findings

### [should-fix] Correct the Cloud Logging filter syntax
- where: `ci-operator/step-registry/gather/gcp-load-balancer/gather-gcp-load-balancer-commands.sh:230-236`
- concern: The filter closes the resource-type group twice (`") ) AND"`). Cloud Logging requires matched parentheses, so `gcloud logging read` rejects this query. Because the wrapper intentionally converts command failures into a JSON error artifact, this silently leaves every run without the requested load-balancer log entries.
- excerpt: |
    "(resource.type=\"gce_forwarding_rule\" OR resource.type=\"http_load_balancer\" OR resource.type=\"tcp_ssl_proxy_rule\" OR resource.type=\"network_tcp_ssl_proxy_rule\") ) AND resource.labels.name=~\"^${INFRA_ID}\""

## Checked

- Authentication and metadata validation run with `errexit`; the later collection phase deliberately remains best-effort.
- `gcloud_json` records a valid JSON error object when an individual GCP command fails.
- Forwarding-rule, backend-service, and health-check describes select regional versus global scope from the list output.
- The ref has the timeout required for a `best_effort` registry step, its generated metadata matches its OWNERS file, and it is sequenced before `ipi-deprovision`.
- The PR's registry/config, metadata, shellcheck, YAML, and three requested GCP rehearsal jobs passed.

## Open questions

- None.
