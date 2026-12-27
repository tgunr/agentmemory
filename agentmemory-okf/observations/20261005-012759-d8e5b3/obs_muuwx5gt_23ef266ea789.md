---
type: CommandRun
title: Reset cron job failure streaks for two jobs
description: Modified /Users/davec/.hermes/cron/jobs.json via inline Python script
resource: agentmemory://observation/obs_muuwx5gt_23ef266ea789
tags: ["cron job failure streak reset", "JSON configuration manipulation", "hermes cron jobs", "commandrun"]
timestamp: 2026-10-05T07:12:39.914301+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

An inline Python script was written to /tmp/fix_cron.py and executed to inspect and repair cron jobs matching ID prefixes 4b310 and 4146a. Two kilocode jobs were found with high failure streaks (10 and 13); their failure_streak was reset to 0 and last_error cleared, then the JSON file was rewritten. This is a maintenance operation to unblock stuck cron jobs.

## Facts
- Script /tmp/fix_cron.py read jobs from /Users/davec/.hermes/cron/jobs.json
- Job 4b310d35c4fd: provider=kilocode, model=kilo-auto/free, streak=10, enabled=True, state=scheduled
- Job 4146a8cc1cca: provider=kilocode, model=kilo-auto/free, streak=13, enabled=False, state=paused
- Both jobs had failure_streak reset to 0 and last_error set to None
- Script executed successfully, exit code 0, output "streaks reset"

## Concepts
- cron job failure streak reset
- JSON configuration manipulation
- hermes cron jobs

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/tmp/fix_cron.py`

_Importance: 5 · Confidence: 1_
