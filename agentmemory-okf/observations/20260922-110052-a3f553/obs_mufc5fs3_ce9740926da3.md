---
type: CommandRun
title: Check port 8787 usage
description: Investigating active processes on port 8787
resource: agentmemory://observation/obs_mufc5fs3_ce9740926da3
tags: ["port monitoring", "process identification", "lsof", "commandrun"]
timestamp: 2026-09-24T09:34:41.950030+00:00
source: agentmemory
session_id: 20260922_110052_a3f553
importance: 3
confidence: 1
---
# Summary

The user executed lsof to identify which process is using port 8787. The output confirms that a python3.1 process with PID 843 is listening on this port.

## Facts
- Port 8787 is occupied by a process named python3.1
- PID 843 is listening on port 8787 (msgsrvr)
- There is an established connection from 10.1.2.7:msgsrvr to pve.local:52376

## Concepts
- port monitoring
- process identification
- lsof

_Importance: 3 · Confidence: 1_
