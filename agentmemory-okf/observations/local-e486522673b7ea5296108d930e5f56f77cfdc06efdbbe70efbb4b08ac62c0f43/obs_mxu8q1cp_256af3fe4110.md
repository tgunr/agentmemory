---
type: CommandRun
title: List Hermes cron mini-system jobs
description: Read jobs.json to enumerate scheduled mini systems jobs
resource: agentmemory://observation/obs_mxu8q1cp_256af3fe4110
tags: ["cron job scheduling", "Hermes profiles", "mini systems jobs", "JSON configuration", "commandrun"]
timestamp: 2026-12-19T09:54:24.217063+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to list Hermes mini-system cron jobs by parsing jobs.json from the user's ~/.hermes profiles directory. The directory check and JSON parse both succeeded, returning a single scheduled backup-system-monthly-check job.

## Facts
- Command executed on user device via terminal tool
- Inspected ~/.hermes/profiles/systems/cron/jobs.json after verifying directory exists
- Found 1 mini systems job: id 90fe00e4e84b, name backup-system-monthly-check
- Command completed successfully with exit code 0 in 571 ms

## Concepts
- cron job scheduling
- Hermes profiles
- mini systems jobs
- JSON configuration

## Files
- `~/.hermes/profiles/systems/cron/jobs.json`

_Importance: 5 · Confidence: 1_
