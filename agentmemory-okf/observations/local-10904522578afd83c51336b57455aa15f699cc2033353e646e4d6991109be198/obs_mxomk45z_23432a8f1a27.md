---
type: Error
title: UnicodeDecodeError reading state store
description: Python script failed while attempting to inspect agent memory files
resource: agentmemory://observation/obs_mxomk45z_23432a8f1a27
tags: ["UnicodeDecodeError", "binary data parsing", "state store", "agent memory", "error"]
timestamp: 2026-12-15T11:35:05.495447+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

An attempt to inspect the agent's internal memory state (sessions, memories, and graph nodes) failed because one of the binary files contains non-UTF-8 data. This prevents the diagnostic script from reading the current session state.

## Facts
- The script attempted to load 'mem:sessions.bin' using UTF-8 encoding.
- A UnicodeDecodeError occurred at byte 0x98 in position 3932504.
- The target data directory is ~/data/agentmemory/data/.

## Concepts
- UnicodeDecodeError
- binary data parsing
- state store
- agent memory

## Files
- `~/data/agentmemory/data/state_store.db`
- `~/data/agentmemory/data/mem:sessions.bin`

_Importance: 5 · Confidence: 1_
