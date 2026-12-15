---
type: discovery
title: Investigate agent memory corruption
description: Checking state store binary files for encoding issues
resource: agentmemory://observation/obs_mxomkgmx_aa2f7a2d17f0
tags: ["binary file corruption", "UTF-8 decoding error", "state store", "JSON serialization", "discovery"]
timestamp: 2026-12-15T11:35:21.657185+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 7
confidence: 1
---
# Summary

The agent attempted to read the agent's internal state files to verify their integrity. All primary binary memory files appear to contain a mix of valid JSON and trailing corrupted/non-UTF-8 bytes, suggesting a potential storage format issue or file corruption.

## Facts
- File ~/data/agentmemory/data/state_store.db/mem%3Asessions.bin failed to decode as UTF-8 (invalid start byte 0x98).
- File mem%3Amemories.bin failed to decode as UTF-8 (invalid start byte 0x9c).
- File mem%3Agraph%3Anodes.bin failed to decode as UTF-8 (invalid start byte 0x89).
- The binary tails suggest valid JSON content followed by non-UTF-8 trailing bytes (e.g., \\x98, \\x9c, \\x89).

## Concepts
- binary file corruption
- UTF-8 decoding error
- state store
- JSON serialization

## Files
- `~/data/agentmemory/data/state_store.db/mem%3Asessions.bin`
- `~/data/agentmemory/data/state_store.db/mem%3Amemories.bin`
- `~/data/agentmemory/data/state_store.db/mem%3Agraph%3Anodes.bin`

_Importance: 7 · Confidence: 1_
