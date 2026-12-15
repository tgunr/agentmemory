---
type: CommandRun
title: Inspect Hermes Cron Jobs
description: Reading the first 3000 characters of the cron jobs configuration
resource: agentmemory://observation/obs_mxo0z60f_ba18214d8d7c
tags: ["cron jobs", "automated task scheduling", "JSON configuration", "AgentMemory REST service", "commandrun"]
timestamp: 2026-12-15T01:30:56.175186+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 4
confidence: 1
---
# Summary

The user inspected the Hermes cron job configuration file to understand the scheduled automated tasks. This revealed audit scripts and memory mirroring tasks that run on a daily schedule.

## Facts
- The file ~/.hermes/cron/jobs.json contains a list of scheduled cron jobs.
- Job '6be6f050b670' (Daily Unfinished-Session Audit) runs 'unfinished_session_audit.py' at 02:00 daily.
- Job '9dfd463ca7d0' (agentmemory-okf-mirror) runs a bash script mirror-okf.sh at 03:00 daily using the 'kilo-auto/free' model.
- The agentmemory-okf-mirror job includes instructions for troubleshooting the AgentMemory REST service on port 3111.

## Concepts
- cron jobs
- automated task scheduling
- JSON configuration
- AgentMemory REST service

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
