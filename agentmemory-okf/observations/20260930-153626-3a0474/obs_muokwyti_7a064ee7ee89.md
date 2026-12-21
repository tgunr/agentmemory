---
type: CommandRun
title: Kill process 88405 and check port 5000 listener
description: Terminal command execution
resource: agentmemory://observation/obs_muokwyti_7a064ee7ee89
tags: ["process termination", "port listening", "lsof", "TCP port 5000", "commandrun"]
timestamp: 2026-09-30T20:49:58.849319+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

Sent SIGTERM to process 88405, waited 2 seconds, force-killed with SIGKILL if still alive, and confirmed the process was terminated ("KILLED"). A follow-up lsof query showed port 5000 remains occupied by process 4796 (ControlCe, user davec) listening on both IPv4 and IPv6, meaning the port is held by a different process than the one killed.

## Facts
- Process 88405 was terminated with SIGTERM, then SIGKILL if needed; verification confirmed "KILLED"
- TCP port 5000 is still in LISTEN state after killing 88405
- Process 4796 (ControlCe, user davec) is listening on *:5000 over both IPv4 and IPv6
- Command exit code was 0 with no errors

## Concepts
- process termination
- port listening
- lsof
- TCP port 5000

_Importance: 4 · Confidence: 1_
