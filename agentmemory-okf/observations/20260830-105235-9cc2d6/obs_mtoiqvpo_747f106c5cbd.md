---
type: CommandRun
title: Identified 3 at-risk cron jobs lacking pinned provider/model
description: Python analysis of /Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json
resource: agentmemory://observation/obs_mtoiqvpo_747f106c5cbd
tags: ["cron jobs", "provider snapshot", "model snapshot", "pinned configuration", "trabajos cron", "commandrun"]
timestamp: 2026-09-05T15:09:33.299797+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A Python one-liner scanned cron-jobs.json for jobs that carry snapshots (provider_snapshot/model_snapshot) without corresponding pinned provider/model fields, indicating configuration drift risk. Three jobs were identified as at-risk, all referencing the same nous provider and tencent/hy3:free model snapshots. This surfaces potential breakage if snapshot values become stale or unpinned.

## Facts
- Script flagged jobs having provider_snapshot or model_snapshot but neither pinned provider nor pinned model
- 3 at-risk jobs found: a9b330e4 "Morning briefing", 4146a8cc "Important-mail monitor", d83aeb52 "Workday start reminder"
- All three have provider_snapshot=nous and model_snapshot=tencent/hy3:free
- Command exited with code 0, no errors

## Concepts
- cron jobs
- provider snapshot
- model snapshot
- pinned configuration
- trabajos cron

## Files
- `/Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json`

_Importance: 5 · Confidence: 1_
