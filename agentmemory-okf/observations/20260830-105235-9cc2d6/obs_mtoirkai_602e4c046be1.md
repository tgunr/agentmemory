---
type: CommandRun
title: Verify cron job pins persisted in backup
description: Python one-liner checked three job IDs in cron-jobs.json backup
resource: agentmemory://observation/obs_mtoirkai_602e4c046be1
tags: ["cron job provider/model pinning", "JSON backup snapshot persistence", "commandrun"]
timestamp: 2026-09-05T15:10:05.139078+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Ran a Python verification script against a cron-jobs.json backup to confirm provider/model pins persisted. All three queried jobs show pinned_provider and pinned_model as None while provider_snapshot=nous and model_snapshot=tencent/hy3:free are retained, indicating snapshots survived but direct pin fields remain unset.

## Facts
- Read /Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json
- Job 4146a8cc1cca "Important-mail monitor": pinned_provider=None, pinned_model=None, provider_snapshot=nous, model_snapshot=tencent/hy3:free
- Job d83aeb5238b5 "Workday start reminder": pinned_provider=None, pinned_model=None, provider_snapshot=nous, model_snapshot=tencent/hy3:free
- Job a9b330e497a5 "Morning briefing": pinned_provider=None, pinned_model=None, provider_snapshot=nous, model_snapshot=tencent/hy3:free
- Command exit_code=0, error=null

## Concepts
- cron job provider/model pinning
- JSON backup snapshot persistence

## Files
- `/Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json`

_Importance: 5 · Confidence: 1_
