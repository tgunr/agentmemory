---
type: CommandRun
title: Run freefall-client connect --help
description: CLI help output for screen capture options
resource: agentmemory://observation/obs_mxxh6sa6_cc2741c9d710
tags: ["CLI help", "screen capture", "freefall client", "commandrun"]
timestamp: 2026-12-21T16:14:41.070896+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

Ran the freefall-client connect help command to inspect available capture options. Output describes screen capture modes (full screen vs single app) but the client failed to connect to the server, so no live session started.

## Facts
- Command executed in /Users/davec/Work/freefall
- freefall-client connect --help printed capture description: whole screen capture sends every window to brain/models; --capture app --target-app NAME sends one app only
- Client could not connect to server (disconnected)
- Exit code 0, no tool error

## Concepts
- CLI help
- screen capture
- freefall client

## Files
- `app/build/freefall-client`

_Importance: 2 · Confidence: 1_
