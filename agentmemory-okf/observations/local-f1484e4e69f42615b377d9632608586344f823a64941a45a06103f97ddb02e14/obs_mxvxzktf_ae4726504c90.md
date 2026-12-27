---
type: CommandRun
title: Inspected AgentMemory cron jobs and launch agents
description: execute_code ran terminal commands to list scheduled jobs and LaunchAgents
resource: agentmemory://observation/obs_mxvxzktf_ae4726504c90
tags: ["cron jobs", "launch agents", "AgentMemory", "OKF mirror", "scheduled tasks", "commandrun"]
timestamp: 2026-12-20T14:29:25.920832+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

An execute_code call inspected the user's scheduled tasks to find AgentMemory-related jobs. It discovered two active cron jobs that sync OKF data and index conversations into the local AgentMemory service on port 3111, while the corresponding com.github.agentmemory.plist LaunchAgent is currently disabled.

## Facts
- 10 cron jobs exist in /Users/davec/.hermes/cron/jobs.json
- Two jobs match agentmem/iii: "agentmemory-okf-mirror" and "nightly-okf-index"
- "agentmemory-okf-mirror" runs bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh and reports to AgentMemory REST on :3111
- "nightly-okf-index" runs /Users/davec/.hermes/scripts/nightly_okf_index.sh to index conversations into local AgentMemory on port 3111
- Crontab includes /Users/davec/.startup/scripts/sync-startup.sh (*/5 * * * *) and a python-cleanup reminder
- LaunchAgent com.github.agentmemory.plist is disabled (suffix disabled-20261219T013907)
- Other hermes LaunchAgents present: basic-memory-obsidian-backfill, gateway, webui-watchdog, webui, com.davec.hermes.gitautocommit

## Concepts
- cron jobs
- launch agents
- AgentMemory
- OKF mirror
- scheduled tasks

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `~/Library/LaunchAgents/com.github.agentmemory.plist.disabled-20261219T013907`

_Importance: 4 · Confidence: 1_
