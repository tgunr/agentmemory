---
type: Error
title: Weather fetch command blocked as dangerous in cron job
description: Cron task attempted curl + python3 weather script
resource: agentmemory://observation/obs_mxxvqyom_fa7c54a57d87
tags: ["cron job security", "dangerous command blocking", "approvals.cron_mode config", "shell command execution", "error"]
timestamp: 2026-12-21T23:02:17.110745+00:00
source: agentmemory
session_id: local-a7f2ae7558e683e24662e032dfedd4a2285a75ea92e0e3fd3e6df755d83ac457
importance: 5
confidence: 1
---
# Summary

A cron job attempted to fetch weather data from wttr.in via curl and parse it with Python, but the terminal tool blocked the command because it executes a just-downloaded file without a user present to approve it. The system recommended enabling cron approvals in config.yaml to allow such dangerous commands in automated contexts.

## Facts
- Command blocked: curl to https://wttr.in/The+Woodlands,Texas?format=j1 piped to python3 parser writing to /tmp/wx.json
- Block reason: dangerous command flagged as "execute a just-downloaded file"; cron jobs run without user present to approve
- Suggested remediation: set approvals.cron_mode: approve in config.yaml
- Task ID: cron:579965e2d62f:130e2d402e9747f18101f12fa91f6221; duration 644ms

## Concepts
- cron job security
- dangerous command blocking
- approvals.cron_mode config
- shell command execution

## Files
- `config.yaml`
- `/tmp/wx.json`

_Importance: 5 · Confidence: 1_
