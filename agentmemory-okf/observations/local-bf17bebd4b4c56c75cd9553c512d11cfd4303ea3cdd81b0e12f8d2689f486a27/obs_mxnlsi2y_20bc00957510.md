---
type: discovery
title: Skill Discovery: hermes-cron
description: Documentation for diagnosing and repairing Hermes cron job failures
resource: agentmemory://observation/obs_mxnlsi2y_20bc00957510
tags: ["inference-config drift", "cron job repair", "Hermes scheduler guardrail", "pinning provider/model", "discovery"]
timestamp: 2026-12-14T18:25:50.986317+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 6
confidence: 1
---
# Summary

The user discovered the `hermes-cron` skill which details how to handle "inference-config drift" errors in scheduled jobs. It highlights a critical pitfall where the standard `cronjob update` tool fails to fix these errors, requiring the specific `hermes cron edit` command instead.

## Facts
- Hermes cron jobs fail with `RuntimeError: Skipped to prevent unintended spend` if the global inference config drifts and the job is unpinned.
- The `cronjob update` tool is broken for pinning: it fails to persist `provider` and `model` into snapshot fields.
- The correct way to pin a job is via the CLI command: `hermes cron edit <job_id> --provider <provider> --model <model>`.
- Cron jobs are persisted in `~/.hermes/cron/jobs.json` and outputs are in `~/.hermes/cron/output/<job_id>/<timestamp>.md`.
- `cron list` may show stale error messages in `Last run:` even after a successful pin; the pin only affects subsequent runs.

## Concepts
- inference-config drift
- cron job repair
- Hermes scheduler guardrail
- pinning provider/model

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 6 · Confidence: 1_
