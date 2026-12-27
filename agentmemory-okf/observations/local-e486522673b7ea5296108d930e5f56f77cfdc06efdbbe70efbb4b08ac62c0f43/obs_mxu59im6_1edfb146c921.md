---
type: CommandRun
title: Edited hermes cron job 6be6f050b670 to add macOS Reminders note
description: Daily Unfinished-Session Audit on pve.local, note about mini.local
resource: agentmemory://observation/obs_mxu59im6_1edfb146c921
tags: ["hermes cron edit", "cron job configuration", "macOS Reminders osascript write-back", "unfinished_session_audit.py", "no-agent mode", "commandrun"]
timestamp: 2026-12-19T08:17:34.590137+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

Updated hermes cron job 6be6f050b670 (Daily Unfinished-Session Audit) by appending an environment-specific note to its prompt. The note clarifies that the Reminders write-back via osascript only works on mini.local, while pve.local should skip that step and report unfinished sessions without it. The command needed explicit user approval due to osascript origin restrictions.

## Facts
- Command: hermes cron edit 6be6f050b670 with dynamically generated prompt via python3 reading /home/davec/.hermes/cron/jobs.json
- Job name: Daily Unfinished-Session Audit; Schedule: 0 2 * * *; Script: unfinished_session_audit.py; Mode: no-agent
- Added note: Reminders write-back uses osascript and only works on Mac (mini.local); on pve.local skip Reminders step and report that write-back must run on mini.local
- Exit code: 0, status: ok, duration_ms: 141345
- Command required user approval because osascript came from script file/pipe/carrier/expansion and could not be reviewed

## Concepts
- hermes cron edit
- cron job configuration
- macOS Reminders osascript write-back
- unfinished_session_audit.py
- no-agent mode

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec`

_Importance: 5 · Confidence: 1_
