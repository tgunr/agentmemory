---
type: Error
title: Terminal command blocked by hardline parser
description: Large inline curl benchmark one-liner saved to blocked script
resource: agentmemory://observation/obs_mt5kxltp_e6406d2d6cb4
tags: ["command blocklist", "recovery script", "export endpoint benchmark", "error"]
timestamp: 2026-08-23T09:03:08.984843+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A benchmark-style curl loop to measure export endpoint latency across session counts was rejected by the hardline command parser due to inline payload size. The script was persisted to disk and can be executed via the provided recovery command.

## Facts
- Command attempted a loop curling http://127.0.0.1:3111/agentmemory/export with maxSessions=1, 50, 200 using a bearer token read from ~/.agentmemory/.env
- Blocked reason: oversized/unparseable inline command payload on unconditional blocklist
- Saved script path: /Users/davec/.hermes/cache/blocked-scripts/blocked-1787475788-089f97ab.sh
- Exit code: -1, status: blocked
- Recovery: run terminal(command="bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1787475788-089f97ab.sh")

## Concepts
- command blocklist
- recovery script
- export endpoint benchmark

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1787475788-089f97ab.sh`

_Importance: 4 · Confidence: 1_
