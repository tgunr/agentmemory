---
type: FileRead
title: Compression recovery reference documentation
description: skill_view read of references/compression-recovery.md in agent-memory-infrastructure
resource: agentmemory://observation/obs_mwuscx1g_08473da3df56
tags: ["compression recovery", "agent memory infrastructure", "state store scanning", "ghost captures", "fileread"]
timestamp: 2026-11-24T14:24:22.084594+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

Read the compression-recovery reference doc for the agent-memory-infrastructure skill. It documents the retry endpoint, full recovery procedure, failure modes, and how to scan the raw state store to distinguish recoverable failed observations from permanently empty ghost captures.

## Facts
- Endpoint POST /agentmemory/compression/retry with body {"sessionId", "limit", "cursor"} and Bearer auth
- Returns attempted, recovered, failed, items, nextCursor, scannedObservations, scannedSessions
- Recovery procedure: list sessions, retry per session paginating via nextCursor, repeat rounds until no progress
- Known failure modes: parse_failed, compression_failed, source_unavailable
- Empty observations (hookType null, no content in toolOutput/toolInput/userPrompt/assistantResponse) are permanently unrecoverable ghost captures
- State store at $AGENTMEMORY_DATA_DIR/data/state_store.db/ as mem%3Aobs%3A*.bin files, one per session
- Available only in AgentMemory v0.9.32+

## Concepts
- compression recovery
- agent memory infrastructure
- state store scanning
- ghost captures

## Files
- `references/compression-recovery.md`

_Importance: 3 · Confidence: 1_
