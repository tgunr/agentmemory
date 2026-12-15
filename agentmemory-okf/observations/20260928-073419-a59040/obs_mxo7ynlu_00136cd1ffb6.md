---
type: discovery
title: Skill Discovery: hermes-cron
description: Understanding Hermes cron job failures and repair procedures
resource: agentmemory://observation/obs_mxo7ynlu_00136cd1ffb6
tags: ["inference-config drift", "spend-guardrail", "cron job pinning", "hermes-cron", "discovery"]
timestamp: 2026-12-15T04:46:29.634579+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 6
confidence: 1
---
# Summary

Discovered the `hermes-cron` skill which details how to diagnose and repair Hermes scheduled jobs that fail due to inference configuration drift. It specifically identifies a common pitfall where the `cronjob` tool cannot be used to pin configurations, necessitating the use of the `hermes cron edit` CLI command.

## Facts
- Hermes cron jobs fail with "RuntimeError: Skipped to prevent unintended spend" when global inference config drifts.
- This occurs when the job's stored `provider_snapshot` or `model_snapshot` differs from the current global config and the job is unpinned.
- The `cronjob update` tool is insufficient for pinning as it fails to persist provider/model into snapshot fields.
- The correct method to pin a job and fix the drift error is using the CLI command: `hermes cron edit <job_id> --provider <provider> --model <model>`.
- Jobs are persisted in `~/.hermes/cron/jobs.json`.

## Concepts
- inference-config drift
- spend-guardrail
- cron job pinning
- hermes-cron

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 6 · Confidence: 1_
