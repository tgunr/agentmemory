---
type: FileRead
title: Read Hermes cron jobs file with monthly backup job
description: Inspected /Users/davec/.hermes/profiles/systems/cron/jobs.json
resource: agentmemory://observation/obs_mtoiwejt_e33dd478786a
tags: ["cron job configuration", "scheduled automation", "backup health check", "sanoid", "syncoid", "rsync.net", "Hermes cron profile", "fileread"]
timestamp: 2026-09-05T15:13:51.006022+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

A read of the Hermes cron jobs file showed a single enabled monthly backup health-check job. The job is scheduled and has succeeded previously, but its last delivery failed with a Telegram chat-not-found error.

## Facts
- Read /Users/davec/.hermes/profiles/systems/cron/jobs.json: 1547 bytes, 47 lines, not truncated.
- Contains one cron job with id 90fe00e4e84b named backup-system-monthly-check; enabled true and state scheduled.
- Job prompt asks to verify sanoid timer active, syncoid not hung, tank pool OK, and rsync.net space healthy, then send a macOS sticky alert and email to davec@polymicro.net.
- Configuration uses script backup-check-monthly.py, provider_snapshot kilocode, model_snapshot kilo-auto/efficient, deliver all, no_agent false, empty skills, and workdir null.
- Schedule is cron expr 0 10 15 * * *; next_run_at 2026-09-15T10:00:00-05:00, last_run_at 2026-07-17T12:49:51.838387-05:00, and last_status ok.
- last_delivery_error is delivery error: Telegram send failed: Chat not found; updated_at is 2026-09-05T10:13:42.053143-05:00.

## Concepts
- cron job configuration
- scheduled automation
- backup health check
- sanoid
- syncoid
- rsync.net
- Hermes cron profile

## Files
- `/Users/davec/.hermes/profiles/systems/cron/jobs.json`

_Importance: 2 · Confidence: 1_
