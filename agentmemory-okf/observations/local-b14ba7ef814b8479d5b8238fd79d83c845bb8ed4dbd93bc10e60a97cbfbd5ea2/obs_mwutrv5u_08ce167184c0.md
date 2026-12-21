---
type: FileRead
title: Read compression-recovery.ts scope parsing logic
description: Reading cursor-based pagination scope validation for compression recovery
resource: agentmemory://observation/obs_mwutrv5u_08ce167184c0
tags: ["TypeScript scope validation", "cursor pagination", "compression recovery", "base64url encoding", "fileread"]
timestamp: 2026-11-24T15:03:59.106109+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Read the compression-recovery.ts source file to inspect its scope parsing and cursor pagination implementation. The file handles validation of compression scope options, cursor encoding/decoding with base64url and hashing fallback, and enforces limits on cursor length and integer range. This is part of the agent memory compression subsystem.

## Facts
- File path: /Users/davec/MCP_Local/agentmemory/src/functions/compression-recovery.ts
- Tool: read_file, duration: 23ms, status: ok
- Defines CompressionScope interface with sessionId, project, agentId, limit, cursor fields
- MAX_CURSOR_LENGTH = 32 * 1024; limit validated as integer 1 to 100
- Cursor encoded as base64url JSON array; falls back to hashed session/observation IDs when exceeding max length
- parseCompressionScope validates unknown keys reject input, requires sessionId or project
- Imports from iii-sdk, ./compress.js, ./compression-state.js, ./audit.js, ../state/frame-guard.js
- Functions visible: parseCompressionScope, scopeKey, writeCursor, readCursor
- Tool output was truncated; full file contents not captured

## Concepts
- TypeScript scope validation
- cursor pagination
- compression recovery
- base64url encoding

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/compression-recovery.ts`

_Importance: 5 · Confidence: 1_
