---
type: CommandRun
title: SSH tunnel to pve.local running but port 3111 not listening
description: Cron task verified tunnel process and port status
resource: agentmemory://observation/obs_my2s1ksq_53b8ba36f56c
tags: ["SSH tunnel / port forwarding", "process monitoring", "cron task", "commandrun"]
timestamp: 2026-12-25T09:17:24.746609+00:00
source: agentmemory
session_id: local-bbff4df02af51bbcbc56e71972d5f67c5d7bb8fe254ee17d59b0a62923364035
importance: 3
confidence: 1
---
# Summary

A cron-scheduled terminal command inspected SSH tunnel process 12326 and checked whether port 3111 was listening locally. The tunnel to pve.local was confirmed active, but grep found no listener on port 3111, producing exit code 1 that the outer hook recorded as an error despite the tool classifying it as benign.

## Facts
- PID 12326 (user davec, PPID 1) runs ssh -N -T tunnel to pve.local forwarding local ports 3111 and 3113
- SSH options: ExitOnForwardFailure=yes, ServerAliveInterval=15, ServerAliveCountMax=3, BatchMode=yes
- Port check via ss -lntp | grep 3111 returned no matches, exit code 1
- Tool wrapper marked is_error=true with error_message "exit 1"; inner tool called it "No matches found (not an error)"
- Task ID: cron:df2ba22a5941:7427159281ac41fa8b884c6d415eb471; duration 143 ms

## Concepts
- SSH tunnel / port forwarding
- process monitoring
- cron task

_Importance: 3 · Confidence: 1_
