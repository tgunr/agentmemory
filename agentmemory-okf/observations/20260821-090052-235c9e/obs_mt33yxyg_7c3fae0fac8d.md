---
type: CommandRun
title: Port 63317 listener check
description: Identified process bound to port 63317
resource: agentmemory://observation/obs_mt33yxyg_7c3fae0fac8d
tags: ["port inspection", "lsof", "process discovery", "commandrun"]
timestamp: 2026-08-21T15:32:45.540081+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A lsof inspection of port 63317 revealed a Python 3 process (PID 10274) listening locally, with the Hermes application (PIDs 9371, 9375) maintaining several established connections to it. This confirms the service on 63317 is a Python-based listener reachable by Hermes.

## Facts
- python3.1 (PID 10274) is LISTENING on TCP localhost:63317
- Hermes (PIDs 9371, 9375) holds multiple ESTABLISHED connections to localhost:63317
- Command used lsof -i TCP:63317 filtered for LISTEN

## Concepts
- port inspection
- lsof
- process discovery

_Importance: 3 · Confidence: 1_
