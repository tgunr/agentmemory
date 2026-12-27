---
type: FileRead
title: hermes-cron-troubleshooting skill viewed
description: Skill content for fixing Hermes cron jobs that error or stop firing
resource: agentmemory://observation/obs_mudz255p_9f36df292d3a
tags: ["Hermes cron troubleshooting", "global inference config drift guardrail", "provider_snapshot / model_snapshot pinning", "jobs.json direct edit", "delivery error diagnosis", "fileread"]
timestamp: 2026-09-23T10:40:27.035663+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 7
confidence: 1
---
# Summary

The skill documents two recurring Hermes cron failure modes. The key trap is that the documented cronjob update command does not actually write the inference pin — those values live in provider_snapshot/model_snapshot in jobs.json and must be edited directly. The second failure mode covers delivery errors after successful runs, with bluebubbles-specific issues deferred to another skill.

## Facts
- Skill path: devops/hermes-cron-troubleshooting/SKILL.md in ~/.hermes/skills/
- Trigger: cronjob list shows last_status "error", or job "did nothing" — full traceback lives in cron/output/<job_id>/<timestamp>.md, not in status string
- Failure 1: "global inference config drifted" guardrail — RuntimeError about provider/model mismatch (e.g. kilocode->nous, kilo-auto/efficient->tencent/hy3:free) on unpinned jobs
- cronjob update silently drops provider/model pin args (echoes model: null even on success); pin lives in provider_snapshot/model_snapshot fields in ~/.hermes/cron/jobs.json
- Fix Failure 1: back up jobs.json, then set provider_snapshot and model_snapshot in job object to match current global config; scheduler re-reads on next tick; run cronjob run <id> to verify
- Failure 2: last_status ok but last_delivery_error set — script ran but delivery failed; bluebubbles errors covered by bluebubbles-gateway skill
- Verification: cronjob run <id> then cronjob list for last_status ok and last_delivery_error null; read freshest output md for resolved status
- Pitfalls: output md files are source of truth; always back up jobs.json before editing; cronjob remove <id> sufficient when underlying service already runs persistently via launchctl

## Concepts
- Hermes cron troubleshooting
- global inference config drift guardrail
- provider_snapshot / model_snapshot pinning
- jobs.json direct edit
- delivery error diagnosis

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/skills/devops/hermes-cron-troubleshooting/SKILL.md`

_Importance: 7 · Confidence: 1_
