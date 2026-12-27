---
type: FileRead
title: Compression recovery reference for agent-memory-infrastructure
description: Read references/compression-recovery.md from skill agent-memory-infrastructure
resource: agentmemory://observation/obs_mwuredfo_8e9532f19a50
tags: ["compression recovery", "AgentMemory", "observation retry", "pagination cursor", "fileread"]
timestamp: 2026-11-24T13:57:30.372235+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

Viewed the compression recovery reference documenting the AgentMemory retry endpoint, its request/response contract, full recovery procedure, and known failure modes. This is operational guidance for recovering failed/pending compressed observations after infrastructure issues.

## Facts
- Recovery endpoint: POST /agentmemory/compression/retry with body {sessionId, limit, cursor}; requires Authorization: Bearer AGENTMEMORY_SECRET
- Only available in AgentMemory v0.9.32+; recovers observations with status failed or pending after model swap, timeout, or outage
- Response fields: attempted, recovered, failed, items, nextCursor, scannedObservations, scannedSessions
- Procedure: list sessions via GET /agentmemory/viewer/sessions, then per session POST with pagination via nextCursor until null, repeat rounds until no further progress
- Known failure modes: parse_failed (non-deterministic, may succeed on retry), compression_failed (may or may not help), source_unavailable (not retryable)
- Scan bounded per request (default 100, max 1000); recovery does not modify already-compressed observations

## Concepts
- compression recovery
- AgentMemory
- observation retry
- pagination cursor

## Files
- `references/compression-recovery.md`

_Importance: 4 · Confidence: 1_
