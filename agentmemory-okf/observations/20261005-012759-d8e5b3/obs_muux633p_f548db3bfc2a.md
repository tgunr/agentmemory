---
type: discovery
title: hermes-cron-troubleshooting skill content
description: Skill for fixing Hermes cron jobs that error or stop firing
resource: agentmemory://observation/obs_muux633p_f548db3bfc2a
tags: ["Hermes cron troubleshooting", "config drift guardrail", "provider_snapshot model_snapshot", "jobs.json direct edit", "delivery error diagnosis", "discovery"]
timestamp: 2026-10-05T07:19:36.751501+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 6
confidence: 1
---
# Summary

Viewed the hermes-cron-troubleshooting skill, which documents two recurring failure modes for Hermes cron jobs: a global inference config drift guardrail that requires directly editing jobs.json snapshot fields (since cronjob update silently drops them), and delivery failures after successful runs. The skill emphasizes reading output md files for full tracebacks and backing up jobs.json before edits.

## Facts
- Skill located at /Users/davec/.hermes/skills/devops/hermes-cron-troubleshooting/SKILL.md
- Two recurring failure modes: global inference config drift guardrail, and delivery failure after successful run
- Config drift error: RuntimeError about provider/model changed (e.g. kilocode -> nous, kilo-auto/efficient -> tencent/hy3:free) on unpinned job
- The cronjob update command does NOT write provider_snapshot/model_snapshot pins; edits jobs.json directly instead
- Pin fields provider_snapshot and model_snapshot live in ~/.hermes/cron/jobs.json job objects
- Back up jobs.json before editing: cp -p ~/.hermes/cron/jobs.json ~/.hermes/cron/jobs.json.bak-$(date +%Y%m%d)
- Set snapshot fields to match current global config; read current default from hermes config get or mirror working jobs
- After editing, run cronjob run <id> to verify last_status becomes ok
- Delivery failures (last_status ok but last_delivery_error set): see bluebubbles-gateway skill
- Full Python traceback lives in cron/output/<job_id>/<timestamp>.md, not in cronjob list status string
- Re-run job from Terminal with hermes cron run <id> to reproduce exact delivery path scheduler uses
- Removing a job via cronjob remove is sufficient when underlying service already runs persistently via launchctl

## Concepts
- Hermes cron troubleshooting
- config drift guardrail
- provider_snapshot model_snapshot
- jobs.json direct edit
- delivery error diagnosis

## Files
- `/Users/davec/.hermes/skills/devops/hermes-cron-troubleshooting/SKILL.md`
- `~/.hermes/cron/jobs.json`

_Importance: 6 · Confidence: 1_
