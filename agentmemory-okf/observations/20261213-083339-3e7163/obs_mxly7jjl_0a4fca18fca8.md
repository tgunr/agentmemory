---
type: FileRead
title: Read gateway status.py lock and PID functions
description: hermes-agent gateway status module, lines 1042-1086
resource: agentmemory://observation/obs_mxly7jjl_0a4fca18fca8
tags: ["gateway runtime lock", "PID file O_CREAT|O_EXCL", "file locking", "session store status coercion", "hermes-agent", "fileread"]
timestamp: 2026-12-13T14:37:55.761927+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 3
confidence: 1
---
# Summary

The agent read a slice of the hermes-agent gateway status module to inspect runtime lock probing and PID record writing. The code shows the gateway uses exclusive file creation (O_CREAT|O_EXCL) for PID files so racing instances surface FileExistsError, and treats lock access errors as inspectable failures rather than absence. This is relevant to understanding the gateway's singleton runtime and session status management.

## Facts
- Read /Users/davec/.hermes/hermes-agent/gateway/status.py at offset 1042, showing lines 1042-1086 of 2105 total lines (file size 104328 bytes)
- _is_gateway_runtime_lock_active_strict probes lock ownership via open("r+") and raises RuntimeError on OSError instead of treating access failures as absence
- write_pid_file writes the process PID record using O_CREAT|O_EXCL so a racing gateway's FileExistsError propagates to the caller
- _write_json_excl creates files with O_CREAT|O_EXCL|O_WRONLY, unlinks the path on failed write, then re-raises
- _coerce_session_store normalizes session store status to ok/unavailable/retrying or unknown
- Read completed successfully with no error (duration 4 ms)

## Concepts
- gateway runtime lock
- PID file O_CREAT|O_EXCL
- file locking
- session store status coercion
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/status.py`

_Importance: 3 · Confidence: 1_
