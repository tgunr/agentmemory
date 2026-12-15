---
type: discovery
title: Skill Discovery: hermes-cron
description: Diagnosis and repair of Hermes scheduled jobs
resource: agentmemory://observation/obs_mxnm0su5_4fcd126fc02c
tags: ["inference config drift", "spend guardrail", "cron job pinning", "Hermes scheduled jobs", "discovery"]
timestamp: 2026-12-14T18:32:18.173230+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 6
confidence: 1
---
# Summary

The user discovered the 'hermes-cron' skill which explains how to handle silent failures in Hermes scheduled jobs. The core issue is inference config drift triggering a spend guardrail, which requires specific CLI commands to fix.

## Facts
- Hermes cron jobs fail with RuntimeError when global inference config drifts (provider/model changes) and the job is unpinned.
- The error message "Skipped to prevent unintended spend" indicates a guardrail violation, not a task failure.
- The `cronjob update` tool is insufficient for pinning; it fails to persist provider/model snapshots.
- The correct way to pin a job and resolve drift is using the CLI: `hermes cron edit <job_id> --provider <provider> --model <model>`.
- Cron jobs are persisted in `~/.hermes/cron/jobs.json`.

## Concepts
- inference config drift
- spend guardrail
- cron job pinning
- Hermes scheduled jobs

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 6 · Confidence: 1_
