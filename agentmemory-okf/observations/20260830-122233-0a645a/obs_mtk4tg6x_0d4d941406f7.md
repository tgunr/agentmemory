---
type: CommandRun
title: SSH background command rejected by terminal tool
description: Attempted to start llama_proxy.py on pve.local via nohup/disown
resource: agentmemory://observation/obs_mtk4tg6x_0d4d941406f7
tags: ["SSH remote execution", "background process management", "nohup/disown", "Hermes process tracking", "commandrun"]
timestamp: 2026-09-02T13:28:33.845444+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local attempted to launch /tmp/llama_proxy.py in the background using nohup/disown and then check port 9091 and tail the log. The terminal tool rejected it because foreground commands must not use shell-level background wrappers; Hermes needs to track the process via background=true instead. The command must be re-issued with the proper background flag, followed by separate readiness and test commands.

## Facts
- Target host: pve.local
- Script: /tmp/llama_proxy.py
- Log file: /tmp/llama_proxy.log
- Target port: 9091
- Exit code: -1
- Error: foreground command uses shell-level background wrappers (nohup/disown/setsid)
- Required fix: re-send with background=true and notify_on_complete=true
- Readiness checks and tests must run in separate commands after launch

## Concepts
- SSH remote execution
- background process management
- nohup/disown
- Hermes process tracking

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
