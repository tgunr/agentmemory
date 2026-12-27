---
type: CommandRun
title: Cron command blocked as dangerous in post_tool_call hook
description: Weather fetch script blocked because cron jobs lack user approval for just-downloaded file execution
resource: agentmemory://observation/obs_mxzb5qwu_adab26495f74
tags: ["cron job approval", "dangerous command blocking", "just-downloaded file execution", "approvals.cron_mode config.yaml", "commandrun"]
timestamp: 2026-12-22T23:01:27.294360+00:00
source: agentmemory
session_id: local-d0cb2127e55a5f9f17fd4bd896bdb713218afbe232ea424ce7101bdf0d0a3602
importance: 5
confidence: 1
---
# Summary

A scheduled cron task attempted to download weather JSON via curl and parse it with Python, but the terminal tool blocked the command as dangerous because cron jobs execute without a user present to approve running just-downloaded files. The hook returned the block message and suggested enabling approvals.cron_mode in config.yaml as an alternative.

## Facts
- Tool: terminal, duration: 262 ms, status: error, is_error: true
- Task ID: cron:579965e2d62f:800dc57d8c414c048a993a42e1ae00e0
- Tool call ID: chatcmpl-tool-326c9dd2d8a54c27b4e2ddcba9a57842
- Blocked command: curl weather data from wttr.in to /tmp/wx_woodlands.json then process with python3 heredoc
- Reason: execute a just-downloaded file flagged dangerous; cron jobs run without user present to approve
- Suggested fix: set approvals.cron_mode: approve in config.yaml to allow dangerous commands in cron
- Exit code: -1, output empty, error message returned as blocked status

## Concepts
- cron job approval
- dangerous command blocking
- just-downloaded file execution
- approvals.cron_mode config.yaml

## Files
- `/tmp/wx_woodlands.json`
- `config.yaml`

_Importance: 5 · Confidence: 1_
