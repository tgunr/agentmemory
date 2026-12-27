---
type: CommandRun
title: SCP file transfer interrupted (exit code 130)
description: Copying paypal_crossref.py to pro.local via scp
resource: agentmemory://observation/obs_mtbi2rt3_3931a333d9e2
tags: ["scp", "file transfer", "SIGINT", "exit code 130", "commandrun"]
timestamp: 2026-08-27T12:29:48.073313+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The scp command to transfer paypal_crossref.py from the local machine to the remote host pro.local was interrupted before completion. Exit code 130 indicates the process received SIGINT, typically from a user pressing Ctrl+C. No additional error details were provided beyond the interruption notice.

## Facts
- Command: scp /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py pro.local:~/Documents/Finance/USAA/analysis/paypal_crossref.py
- Exit code: 130 (process terminated by SIGINT)
- Output: [Command interrupted]
- Timeout: 120 seconds
- Error: null

## Concepts
- scp
- file transfer
- SIGINT
- exit code 130

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 3 · Confidence: 1_
