---
type: CommandRun
title: Check listening ports with lsof
description: Terminal command inspecting ports 8080, 3000, 8000, 9000, and 5000
resource: agentmemory://observation/obs_mt2xotqu_0eeec4e22368
tags: ["lsof port inspection", "listening sockets", "process and user identification", "commandrun"]
timestamp: 2026-08-21T12:36:55.827468+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 2
confidence: 1
---
# Summary

A port-scan style check was run to see whether any service was already listening on the five common development ports. The only listener found was ControlCe (PID 646, user davec) on a service named commplex-main, so none of the queried numeric ports were reported as separately occupied. This helps confirm whether a dev server on one of those ports is already running or needs to be started.

## Facts
- Command ran: lsof -i :8080 -i :3000 -i :8000 -i :9000 -i :5000 with stderr redirected to /dev/null and piped to head -30
- Only one process appeared: ControlCe, PID 646, user davec, holding FD 11u on IPv4 and FD 12u on IPv6, both in LISTEN state
- The listening service NAME shown was commplex-main, not the queried numeric port labels
- No separate rows were printed for the numeric ports 8080, 3000, 8000, 9000, or 5000
- Exit code was 0 and error output was empty

## Concepts
- lsof port inspection
- listening sockets
- process and user identification

_Importance: 2 · Confidence: 1_
