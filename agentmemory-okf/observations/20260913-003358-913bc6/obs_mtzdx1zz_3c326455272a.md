---
type: subagent
title: Hermes cron job repair skill viewed
description: skill_view invoked for hermes-cron
resource: agentmemory://observation/obs_mtzdx1zz_3c326455272a
tags: ["Hermes cron jobs", "inference config drift", "hermes cron edit CLI", "provider_snapshot model_snapshot", "subagent"]
timestamp: 2026-09-13T05:39:51.260192+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the hermes-cron skill documentation, which explains how to diagnose and repair Hermes scheduled jobs failing due to global inference-config drift. The root cause is mismatched provider_snapshot/model_snapshot fields versus current global config, causing the scheduler to block unpinned jobs to prevent unintended spend. The cronjob update tool does not work for pinning; the correct fix is the hermes cron edit CLI command or direct jobs.json editing, followed by verifying against hermes config get outputs.

## Facts
- Skill name: hermes-cron; description: Fix Hermes cron jobs broken by inference-config drift
- Cron jobs persisted in ~/.hermes/cron/jobs.json; per-run output under ~/.hermes/cron/output/<job_id>/<timestamp>.md
- Symptom: last_status "error" with RuntimeError about spend-guardrail due to inference config drift (e.g., kilocode -> nous, kilo-auto/efficient -> tencent/hy3:free)
- Cause: provider_snapshot/model_snapshot in jobs.json differ from current global config and job is unpinned, so scheduler refuses to run
- cronjob update tool cannot persist provider/model snapshots; returns "No updates provided" or null fields
- Working pin path: hermes cron edit <job_id> --provider <provider> --model <model> (CLI, not cronjob update tool)
- Confirm current defaults with hermes config get model / hermes config get provider
- Stale-history caveat: cron list still prints old drift error after pinning; pin affects next run only
- Reference document: references/jobs-json-pin-fields.md

## Concepts
- Hermes cron jobs
- inference config drift
- hermes cron edit CLI
- provider_snapshot model_snapshot

## Files
- `~/.hermes/cron/jobs.json`
- `references/jobs-json-pin-fields.md`

_Importance: 5 · Confidence: 1_
