---
type: CommandRun
title: Check port 3111 status
description: Verifying if a process is listening on TCP port 3111
resource: agentmemory://observation/obs_mx3217rq_bb5f0ce28cc2
tags: ["network port monitoring", "lsof", "TCP LISTEN state", "commandrun"]
timestamp: 2026-11-30T09:17:21.686221+00:00
source: agentmemory
session_id: local-6afcb5d19971e4cf412f4dea87b83ebf385dd02ae064fbf0299e9388344ca9bf
importance: 2
confidence: 1
---
# Summary

The user executed an lsof command to identify what service is bound to port 3111. The command confirmed that the process 'iii' (PID 712) is currently listening on that port.

## Facts
- Port 3111 is active and in LISTEN state on 127.0.0.1
- Process 'iii' with PID 712 is occupying the port
- The user running the process is 'davec'

## Concepts
- network port monitoring
- lsof
- TCP LISTEN state

_Importance: 2 · Confidence: 1_
