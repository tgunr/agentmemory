---
type: CommandRun
title: Nightly OKF index script launched as background process
description: Cron task executed bash /home/davec/.hermes/scripts/nightly_okf_index.sh with 1800s timeout
resource: agentmemory://observation/obs_mxzx730r_711c92c510bd
tags: ["background process management", "cron job", "shell script execution", "commandrun"]
timestamp: 2026-12-23T09:18:21.195109+00:00
source: agentmemory
session_id: local-3283a22a68c177769f1d5dd798ab1a8d8bf47162064ce00be1c50709a7d14029
importance: 5
confidence: 1
---
# Summary

A cron-triggered nightly index script was launched via terminal. Because the requested 1800s timeout exceeded the 600s foreground limit, it was automatically promoted to a tracked background process. The agent must use process_manage with action='wait' to retrieve the result, as this session cannot receive async completion notifications.

## Facts
- Command: bash /home/davec/.hermes/scripts/nightly_okf_index.sh, timeout 1800s
- Process started as background (PID 610414, session_id proc_b16bfee079a5) because 1800s exceeded the 600s foreground cap
- Exit code 0, no error; status ok
- Task ID: cron:df2ba22a5941:5c23e06217fb44c382a7c07b129b85c1
- Completion notifications unavailable; must block on result via process_manage(action='wait', session_id=..., timeout=120)

## Concepts
- background process management
- cron job
- shell script execution

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
