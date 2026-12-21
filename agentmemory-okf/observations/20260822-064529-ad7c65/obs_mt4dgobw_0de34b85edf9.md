---
type: CommandRun
title: Check gateway TCP listener ports
description: Comparing .venv gateway PID 23548 vs venv gateway PID 84334
resource: agentmemory://observation/obs_mt4dgobw_0de34b85edf9
tags: ["network port diagnostics", "lsof TCP listener", "gateway process communication", "commandrun"]
timestamp: 2026-08-22T12:46:15.593819+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 3
confidence: 1
---
# Summary

The command attempted to identify which gateway the desktop is communicating with by inspecting TCP listeners for two gateway PIDs. Neither PID 23548 nor PID 84334 had any listening TCP ports, indicating the gateways are not currently accepting network connections. The only listeners found were unrelated system processes, so the desktop-gateway port mapping remains unresolved.

## Facts
- Used lsof to check TCP LISTEN ports for .venv gateway PID 23548 and venv gateway PID 84334
- Neither gateway PID showed any active TCP listener connections
- Output contained only system processes: rapportd (PID 619) on ports 49152, 55261, 55262 and ControlCe (PID 646) on port 7000
- grep for python.*hermes processes returned no results

## Concepts
- network port diagnostics
- lsof TCP listener
- gateway process communication

_Importance: 3 · Confidence: 1_
