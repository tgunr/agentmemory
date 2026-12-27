---
type: file_edit
title: Add try/catch around JSON.stringify in export function
description: src/functions/export-import.ts
resource: agentmemory://observation/obs_mt5l8yyc_7c0cbeb5d387
tags: ["error handling", "JSON serialization", "try/catch pattern", "temp file export", "file_edit"]
timestamp: 2026-08-23T09:11:59.211064+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

The patch adds defensive error handling around JSON serialization in the memory export function so that circular references or malformed data do not crash the invocation. Instead of failing silently, it logs the error with diagnostic counts and returns a bounded error handle, keeping the WebSocket result frame small by writing the payload to a temp file only on success.

## Facts
- Modified /Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts around line 177
- Wrapped JSON.stringify(exportData) in try/catch to handle circular refs and unexpected shapes
- Changed declaration from const payload to let payload: string to allow assignment inside try block
- On failure logs error via logger.error with sessions, observations, and memories counts
- On failure returns bounded object: { path: null, error: "serialize_failed", detail, sessions, observations, memories }
- Lint check was skipped because project tsconfig.json prevents per-file tsc from resolving aliases/globals

## Concepts
- error handling
- JSON serialization
- try/catch pattern
- temp file export

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts`

_Importance: 5 · Confidence: 1_
