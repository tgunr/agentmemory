---
type: CommandRun
title: List Hermes cron jobs
description: Inspecting scheduled tasks via jobs.json
resource: agentmemory://observation/obs_mxo0z7t5_cd8b1194b244
tags: ["cron jobs", "task scheduling", "JSON configuration", "commandrun"]
timestamp: 2026-12-15T01:30:58.505748+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 3
confidence: 1
---
# Summary

The user executed a python command to parse and display the contents of the Hermes cron jobs configuration file. This provides visibility into the currently scheduled automated tasks and their last execution times.

## Facts
- Cron jobs configuration is stored in ~/.hermes/cron/jobs.json
- Jobs include: Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, Important-mail monitor, Evening wind-down, Workday start reminder, Kilo usage meter, shared-skills-sync, plex-support-reply-watch, and GPU price monitor
- All listed jobs are currently enabled (True)

## Concepts
- cron jobs
- task scheduling
- JSON configuration

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
