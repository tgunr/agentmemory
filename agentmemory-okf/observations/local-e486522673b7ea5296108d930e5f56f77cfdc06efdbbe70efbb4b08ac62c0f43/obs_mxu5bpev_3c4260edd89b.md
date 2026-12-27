---
type: CommandRun
title: Hermes cron job status inspection
description: Terminal command checked scheduler status and job 4b310d35c4fd configuration
resource: agentmemory://observation/obs_mxu5bpev_3c4260edd89b
tags: ["cron job management", "hermes CLI scheduler", "job configuration inspection", "commandrun"]
timestamp: 2026-12-19T08:19:16.711230+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron scheduler, confirming the gateway is running with 8 active jobs. It verified that job ID '90fe00e4e84b' does not exist in jobs.json or the cron list, and extracted the disabled status and daily 3:00 AM schedule of job '4b310d35c4fd' ('hermes-conversations-okf-mirror').

## Facts
- Grep count for ID '90fe00e4e84b' was 0 in both ~/.hermes/cron/jobs.json and 'hermes cron list --all'
- Scheduler gateway is running (PID 2235991) serving profiles default, ctc, free, systems
- 8 active jobs exist; next run scheduled for 2026-12-19T02:30:00-06:00
- Job '4b310d35c4fd' named 'hermes-conversations-okf-mirror' has schedule '0 3 * * *' and enabled=False
- Command was auto-approved via a previously saved 'always' approval for script execution via -c flag

## Concepts
- cron job management
- hermes CLI scheduler
- job configuration inspection

## Files
- `/home/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
