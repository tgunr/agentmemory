---
type: CommandRun
title: Inspect Hermes runtime active sessions
description: Read active_sessions.json and list runtime directory
resource: agentmemory://observation/obs_mtydoltd_1cd05529a835
tags: ["session registry", "liveness tracking", "Hermes runtime", "commandrun"]
timestamp: 2026-09-12T12:45:30.861028+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The command displayed the current Hermes runtime session registry and directory contents. Two desktop sessions are recorded under the same process, each with its own live session identifier and liveness tracking enabled.

## Facts
- active_sessions.json contains two desktop session entries sharing PID 78956
- Session IDs are 20260911_132154_aa1192 and 20260912_071642_47f640
- Live session IDs are 04849b2e and f4e7a94e respectively
- Both entries have track_liveness set to true
- Runtime directory contains active_sessions.json and an empty active_sessions.lock file

## Concepts
- session registry
- liveness tracking
- Hermes runtime

## Files
- `~/.hermes/runtime/active_sessions.json`
- `~/.hermes/runtime/active_sessions.lock`

_Importance: 2 · Confidence: 1_
