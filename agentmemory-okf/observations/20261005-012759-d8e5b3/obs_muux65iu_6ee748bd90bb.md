---
type: FileRead
title: hermes-cron skill: inference-config drift repair
description: Skill document for diagnosing/repairing Hermes scheduled jobs broken by config drift
resource: agentmemory://observation/obs_muux65iu_6ee748bd90bb
tags: ["Hermes cron", "inference config drift", "spend guardrail", "provider_snapshot", "model_snapshot", "cronjob tool", "fileread"]
timestamp: 2026-10-05T07:19:39.891986+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 7
confidence: 1
---
# Summary

Skill document explaining that Hermes cron failures labeled as task errors are usually the scheduler's spend-guardrail firing due to inference-config drift between a job's stored snapshots and current global config. It documents the trap that cronjob update cannot pin, the working CLI pin path via hermes cron edit, stale-history caveat, and direct jobs.json edit fallback.

## Facts
- Hermes cron jobs store provider_snapshot and model_snapshot at creation; scheduler compares to current global inference config
- If snapshots differ AND job is unpinned, scheduler refuses to run with RuntimeError about spend guardrail; job task never executes
- Common false symptom: job reports last_status error though underlying service is healthy
- cronjob update tool does NOT persist provider/model into snapshot fields; do not loop on it
- Working pin path: `hermes cron edit <job_id> --provider <provider> --model <model>` using current global values from `hermes config get model`
- After pinning, `cron list` still prints old drift error (stale history); pin affects next run only
- Drift guardrail fires for ALL jobs created before the config change; pin every affected job
- Direct edit fallback: backup ~/.hermes/cron/jobs.json then patch provider_snapshot/model_snapshot to current config
- Jobs persisted in ~/.hermes/cron/jobs.json; per-run output under ~/.hermes/cron/output/<job_id>/<timestamp>.md

## Concepts
- Hermes cron
- inference config drift
- spend guardrail
- provider_snapshot
- model_snapshot
- cronjob tool

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 7 · Confidence: 1_
