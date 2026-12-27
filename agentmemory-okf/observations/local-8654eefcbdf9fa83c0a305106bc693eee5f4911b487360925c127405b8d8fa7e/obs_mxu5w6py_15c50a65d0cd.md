---
type: CommandRun
title: Agentmemory sessions reachable; viewer endpoint unreachable
description: SSH check from mini.local to local viewer host failed
resource: agentmemory://observation/obs_mxu5w6py_15c50a65d0cd
tags: ["agentmemory API", "SSH remote check", "viewer connectivity", "commandrun"]
timestamp: 2026-12-19T08:35:12.262900+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

The command verified that the agentmemory API on 10.1.2.1:3111 is reachable and reports 10657 sessions with 50811 observations. The follow-up viewer request from mini.local to 10.1.2.1:3113 failed to connect, indicating the viewer service is not listening or is blocked on that host/port.

## Facts
- SSH command to mini.local completed successfully
- Agentmemory sessions endpoint returned 10657 sessions and 50811 observations
- Viewer request from mini.local to http://10.1.2.1:3113/ failed with HTTP 000
- curl exited with code 7: failed to connect to host

## Concepts
- agentmemory API
- SSH remote check
- viewer connectivity

_Importance: 4 · Confidence: 1_
