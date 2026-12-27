---
type: Observation
title: hermes-cron skill: fix cron jobs broken by inference-config drift
description: skill_view returned the hermes-cron operational guide for Hermes scheduled job repair
resource: agentmemory://observation/obs_mxwu7n70_4796d72dda69
tags: ["Hermes cron jobs", "inference-config drift", "spend-guardrail", "provider_snapshot model_snapshot", "hermes cron edit CLI", "cronjob update tool limitation", "observation"]
timestamp: 2026-12-21T05:31:29.964582+00:00
source: agentmemory
session_id: local-ac6f5867aba4826a3ed0181816cae0bf0621841bf0fa60203b1460c9961a81ba
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the hermes-cron skill content, which documents diagnosing and repairing Hermes cron jobs that fail due to inference-config drift. The root cause is a spend-guardrail that blocks unpinned jobs when the global provider/model changed since creation. The documented fix is to use `hermes cron edit` (CLI), not the `cronjob update` tool, because the latter does not persist provider/model snapshot fields.

## Facts
- Skill name: hermes-cron; description: Fix Hermes cron jobs broken by inference-config drift
- Cron jobs are managed by the `cronjob` tool and persisted in `~/.hermes/cron/jobs.json`; per-run output under `~/.hermes/cron/output/<job_id>/<timestamp>.md`
- Symptom: RuntimeError "Skipped to prevent unintended spend: global inference config drifted" when provider (kilocode -> nous) or model (kilo-auto/efficient -> tencent/hy3:free) snapshot differs from current global config and job is unpinned
- `cronjob action=update ... provider=... model=...` does NOT persist snapshot fields (returns "No updates provided" or null); do not loop on it
- Working pin path is CLI `hermes cron edit <job_id> --provider <provider> --model <model>` using current values from `hermes config get model`
- After pinning, `cron list` still prints old drift error in Last run line; that is stale history, not current state; pin affects next run only
- Drift guardrail fires for ALL jobs created before config change; pin every affected job named by the `hermes config set model.*` warning

## Concepts
- Hermes cron jobs
- inference-config drift
- spend-guardrail
- provider_snapshot model_snapshot
- hermes cron edit CLI
- cronjob update tool limitation

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/output/<job_id>/<timestamp>.md`

_Importance: 5 · Confidence: 1_
