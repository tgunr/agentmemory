---
type: file_edit
title: Add temp file export path helper to export-import.ts
description: Workaround for WebSocket frame size limit on large export payloads (#814-followup)
resource: agentmemory://observation/obs_mt5l4pa1_b7bb949613bf
tags: ["WebSocket frame size limit", "temporary file export", "Node.js fs/promises", "issue #814-followup", "export payload workaround", "file_edit"]
timestamp: 2026-08-23T09:08:40.049905+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 6
confidence: 1
---
# Summary

The patch added Node.js file system and path imports plus an exportTmpPath helper to export-import.ts. This implements a workaround for issue #814 where the full export payload exceeds WebSocket frame size, causing false "Invocation stopped" errors. The export will now write to a temp file and return only its path so the REST handler can stream bytes directly over HTTP. LSP flags the new imports/function as unused because downstream consumption has not been added yet.

## Facts
- Modified /Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts via patch replace
- Added imports: writeFile, unlink from node:fs/promises; tmpdir from node:os; join from node:path
- Added exportTmpPath(tag: string): string returning join(tmpdir(), `agentmemory-export-${tag}-${process.pid}.json`)
- Comment explains #814-followup: 15K+ observations + global scopes payload too large for iii trigger/state WS channel
- Workaround writes blob to temp file and returns path; REST handler streams file bytes over HTTP, not WS
- LSP diagnostics report unused imports and unused exportTmpPath (expected, consumers added later)
- Lint skipped: project tsconfig.json detected, per-file tsc skipped

## Concepts
- WebSocket frame size limit
- temporary file export
- Node.js fs/promises
- issue #814-followup
- export payload workaround

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts`

_Importance: 6 · Confidence: 1_
