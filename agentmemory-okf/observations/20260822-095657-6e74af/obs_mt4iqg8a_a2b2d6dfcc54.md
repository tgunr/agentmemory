---
type: CommandRun
title: Check if Hermes gateway and desktop app are running
description: Process inspection on macOS
resource: agentmemory://observation/obs_mt4iqg8a_a2b2d6dfcc54
tags: ["gateway process", "desktop app", "process inspection", "commandrun"]
timestamp: 2026-08-22T15:13:49.733947+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Inspected running processes to determine gateway and desktop app status. The desktop Electron app is active, and at least three Python gateway serve instances are running simultaneously, including one on the develop profile. Output was truncated so additional processes may exist.

## Facts
- Hermes desktop app (Hermes.app) is running, PID 14776, started 9:13 AM
- Multiple gateway serve processes running: PID 38051 (develop profile, started 9:48 AM), PID 27524 (started 9:30 AM), PID 30123 (started 9:33 AM)
- All serve processes bind to 127.0.0.1 with port 0 (auto-assigned)
- Electron renderer/gpu/utility helper processes present for desktop app

## Concepts
- gateway process
- desktop app
- process inspection

_Importance: 3 · Confidence: 1_
