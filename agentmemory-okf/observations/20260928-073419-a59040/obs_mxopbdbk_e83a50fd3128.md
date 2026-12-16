---
type: discovery
title: Skill Discovery: hermes-cron
description: Details on diagnosing and repairing Hermes scheduled job drift errors
resource: agentmemory://observation/obs_mxopbdbk_e83a50fd3128
tags: ["Hermes cron jobs", "inference-config drift", "spend-guardrail", "snapshot pinning", "hermes cron edit", "discovery"]
timestamp: 2026-12-15T12:52:16.304357+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 7
confidence: 1
---
# Summary

The agent discovered the `hermes-cron` skill, which provides critical instructions for resolving silent failures in scheduled jobs caused by inference configuration drift. It highlights a specific pitfall where the standard update tool fails to persist snapshots, requiring the use of the `hermes cron edit` CLI instead.

## Facts
- Hermes cron jobs are managed via `cronjob` tool and stored in `~/.hermes/cron/jobs.json`.
- A common error is "RuntimeError: Skipped to prevent unintended spend" due to global inference-config drift.
- The `cronjob update` tool fails to pin provider/model snapshots correctly.
- The correct way to fix drift is using the CLI command: `hermes cron edit <job_id> --provider <provider> --model <model>`.
- Pinning ensures the job's `provider_snapshot` and `model_snapshot` match the current global config.

## Concepts
- Hermes cron jobs
- inference-config drift
- spend-guardrail
- snapshot pinning
- hermes cron edit

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/output/<job_id>/<timestamp>.md`

_Importance: 7 · Confidence: 1_
