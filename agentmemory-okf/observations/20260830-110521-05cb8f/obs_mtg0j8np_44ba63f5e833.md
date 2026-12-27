---
type: CommandRun
title: AM service status check returned ok
description: Ran python3 ~/.hermes/scripts/am.py status via terminal
resource: agentmemory://observation/obs_mtg0j8np_44ba63f5e833
tags: ["agent memory service status", "vector store", "AM service viewer", "commandrun"]
timestamp: 2026-08-30T16:17:34.352546+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

A status check was run against the agent memory service using ~/.hermes/scripts/am.py. The service reported healthy status with a vector size of 2052 and viewer enabled on port 3113. Indexed document counts for kilo and hermes remain unknown.

## Facts
- Service: agentmemory
- Status: ok
- Vector size: 2052
- Viewer port: 3113
- Viewer skipped: False
- Indexed kilo: ? (approx)
- Indexed hermes: ? (approx)
- Exit code: 0, no error

## Concepts
- agent memory service status
- vector store
- AM service viewer

## Files
- `~/.hermes/scripts/am.py`

_Importance: 3 · Confidence: 1_
