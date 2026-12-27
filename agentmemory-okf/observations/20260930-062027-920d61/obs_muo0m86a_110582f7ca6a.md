---
type: CommandRun
title: Inspected Hermes desktop log for SSH dashboards and 404s
description: Tail of ~/.hermes/logs/desktop.log from 2026-09-30
resource: agentmemory://observation/obs_muo0m86a_110582f7ca6a
tags: ["Hermes desktop logs", "SSH dashboard", "SSH port forwarding", "session API 404", "Python SyntaxWarning", "WSL PATH", "commandrun"]
timestamp: 2026-09-30T11:21:45.439417+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

A terminal command tailed ~/.hermes/logs/desktop.log to inspect the newest Hermes desktop logs. It showed multiple SSH-launched remote dashboards with port forwards, repeated 404 Session not found errors for session message and timeline requests, and a Python SyntaxWarning in pm/shell.py.

## Facts
- The terminal command changed to ~/.hermes/logs and printed the last 45 raw lines of desktop.log; the tool output was truncated.
- Logs show remote platform Darwin/arm64 and two Hermes versions: v0.21.3 (upstream 490e6b59, local e175cc40 +1 carried commit) and v0.21.4 (upstream 07610317, local 758dfae1 +1 carried commit).
- Remote dashboard PIDs 14574 and 1695110 bound ports 49198 and 41447; forwards were 127.0.0.1:60917 to 127.0.0.1:49198 and 127.0.0.1:60932 to 127.0.0.1:41447.
- GET /api/sessions/20260930_060532_5f863d/messages and /timeline returned 404 with detail Session not found at 06:05:32; session 20260930_061238_e12ce3 also returned 404 at 06:12:38.
- A SyntaxWarning at /Users/davec/.hermes/hermes-agent/pm/shell.py:13 flags an invalid \W escape sequence; nearby log text mentions C:\Windows\System32\bash.exe as the WSL launcher stub first on PATH.

## Concepts
- Hermes desktop logs
- SSH dashboard
- SSH port forwarding
- session API 404
- Python SyntaxWarning
- WSL PATH

## Files
- `~/.hermes/logs/desktop.log`
- `/Users/davec/.hermes/hermes-agent/pm/shell.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-main.mjs`

_Importance: 3 · Confidence: 1_
