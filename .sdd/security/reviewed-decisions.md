# Reviewed security decisions

Ledger of triage outcomes from `/dependency-security-refresh` runs, so a periodic run
does not re-triage the same finding from scratch. It records IDs and reasoning only,
never secret values. A carried decision never suppresses a scanner; it only skips
re-investigation until its `Recheck when` condition occurs.

| ID (aliases) | Package / file | Affected range or location | Decision | Evidence | Decided (who, date) | Recheck when |
|--------------|----------------|----------------------------|----------|----------|---------------------|--------------|
| zizmor `unpinned-images` (pedantic); container images pinned by tag, not digest | `ghcr.io/zaproxy/zaproxy:stable`, `bkimminich/juice-shop:v20.4.0` | `.github/workflows/dast.yml:23,41`; `labs/docker-compose.yml:10,17` | ACCEPTED_RISK | Verdict PRESENT (lab tooling only). `dast.yml` runs on `workflow_dispatch` only with `permissions: contents: read`; compose binds to `127.0.0.1` only. Tags kept on purpose for readability (comment at `dast.yml:22`). Advisory severity high (zizmor rule) → LOW after calibration | Repository owner, 2026-12-01 | 2027-03-01 (90 days), or when `dast.yml` gains an automatic trigger (`push`, `pull_request`, `schedule`) or write permissions |
