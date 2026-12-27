---
type: FileRead
title: Hermes cron troubleshooting skill retrieved
description: skill_view for hermes-cron-troubleshooting
resource: agentmemory://observation/obs_muuww4c8_c2e308558ae0
tags: ["Hermes cron jobs", "inference config drift guardrail", "provider_snapshot model_snapshot jobs.json", "bluebubbles-gateway", "fileread"]
timestamp: 2026-10-05T07:11:51.795477+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The agent retrieved the hermes-cron-troubleshooting skill, which documents recurring Hermes cron job failures and their fixes. The key operational detail is that the drift guardrail is controlled by provider_snapshot/model_snapshot in ~/.hermes/cron/jobs.json, not by the cronjob update command's provider/model arguments, which are silently dropped. Output markdown files in cron/output/ are the authoritative source for why a run failed.

## Facts
- Skill name: hermes-cron-troubleshooting; path: devops/hermes-cron-troubleshooting/SKILL.md; dir: /Users/davec/.hermes/skills/devops/hermes-cron-troubleshooting
- Failure 1: "global inference config drifted" RuntimeError fires when provider/model changed since job creation and job is unpinned (e.g. kilocode/kilo-auto/efficient -> nous/tencent/hy3:free)
- cronjob update silently drops provider/model args; provider_snapshot and model_snapshot fields in ~/.hermes/cron/jobs.json control the drift guardrail and must be set by editing jobs.json directly
- Fix for Failure 1: back up ~/.hermes/cron/jobs.json, set provider_snapshot and model_snapshot to current config values, save, then run cronjob run <id>
- Failure 2: last_status ok but last_delivery_error set means script ran but delivery failed; handled by bluebubbles-gateway skill
- cron/output/<job_id>/<timestamp>.md files are source of truth for run failures; cronjob list only shows final status string
- cronjob remove <id> is sufficient when underlying service runs persistently via launchctl

## Concepts
- Hermes cron jobs
- inference config drift guardrail
- provider_snapshot model_snapshot jobs.json
- bluebubbles-gateway

## Files
- `devops/hermes-cron-troubleshooting/SKILL.md`
- `~/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
