---
type: CommandRun
title: Port 63317 in use by python3 process
description: lsof check confirms a listener on localhost:63317
resource: agentmemory://observation/obs_mt33z8tn_77a2473faf43
tags: ["port availability", "lsof", "process listener", "commandrun"]
timestamp: 2026-08-21T15:32:59.624187+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 0.9
---
# Summary

A port check revealed an active listener on localhost:63317 owned by python3.1 (PID 10274). This confirms the port is occupied, which may explain connection or startup conflicts for any service expecting that port.

## Facts
- Process python3.1 (PID 10274, user davec) is listening on TCP localhost:63317
- lsof exit code 0 with one matching LISTEN entry

## Concepts
- port availability
- lsof
- process listener

_Importance: 3 · Confidence: 0.9_
