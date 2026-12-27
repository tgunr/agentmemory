---
type: Search
title: Viewed Hermes cron troubleshooting skill
description: skill_view tool returned hermes-cron-troubleshooting skill content
resource: agentmemory://observation/obs_mue1cttp_1cf15f146de9
tags: ["Hermes cron jobs", "cronjob tool", "provider_snapshot model_snapshot", "guardrail drift", "jobs.json", "search"]
timestamp: 2026-09-23T11:44:44.795942+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the hermes-cron-troubleshooting skill, which documents how to fix Hermes recurring cron jobs that error or stop firing. The skill covers two failure modes: global inference config drift guardrail (fixed by editing jobs.json snapshot fields directly, since cronjob update drops those args) and delivery failures after successful runs. It emphasizes that cron/output markdown files are the source of truth for why a run failed.

## Facts
- Skill name: hermes-cron-troubleshooting; description: Fix Hermes cron jobs that error or stop firing.
- Skill path: devops/hermes-cron-troubleshooting/SKILL.md; directory: /Users/davec/.hermes/skills/devops/hermes-cron-troubleshooting
- Failure 1 is guardrail drift: RuntimeError about provider/model snapshot mismatch when job is unpinned.
- cronjob update silently drops provider/model args; pin must be set via provider_snapshot/model_snapshot in ~/.hermes/cron/jobs.json directly.
- Failure 2 is delivery failure: last_status ok but last_delivery_error set; see bluebubbles-gateway for bluebubbles errors.
- Job output md files at cron/output/<job_id>/<timestamp>.md are source of truth for run failures.
- Fix: back up jobs.json, set provider_snapshot and model_snapshot to current config, then cronjob run <id>.

## Concepts
- Hermes cron jobs
- cronjob tool
- provider_snapshot model_snapshot
- guardrail drift
- jobs.json

## Files
- `devops/hermes-cron-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
