---
type: Search
title: Search for compression API routes in agentmemory TypeScript source
description: Search in /Users/davec/MCP_Local/agentmemory/src with glob *.ts, limit 20
resource: agentmemory://observation/obs_mwutpsq8_d48c8d5d99eb
tags: ["compression API endpoints", "compression-state module", "compression recovery", "TypeScript route registration", "agentmemory MCP server", "search"]
timestamp: 2026-11-24T15:02:22.640413+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

The agent searched the agentmemory TypeScript codebase to locate compression-related routing and state modules. Results show the compression API endpoints are wired in the triggers and invoked by the CLI, with shared compression state and recovery modules across functions. This helps map how compression requests flow from CLI/API to internal state handling.

## Facts
- Search pattern: agentmemory/compression|/compression|rest.*route|route.*rest, scoped to /Users/davec/MCP_Local/agentmemory/src, file_glob *.ts, limit 20
- Total matches reported: 15 across multiple files
- API endpoints /agentmemory/compression and /agentmemory/compression/retry are registered in src/triggers/api.ts at lines 993 and 1001 via registerCompressionApi
- CLI command fetches ${options.base}/agentmemory/compression[/retry] in src/cli/compression.ts line 38, with parseCompressionScope imported from ../functions/compression-recovery.js
- src/cli.ts line 1601 comments that /agentmemory/* routes 404 until a full engine restart
- Compression logic is centralized in src/functions/compression-state.ts exporting compressionRaw, needsCompression, observationRevision, pendingCompression, markCompressionDispatchFailed
- Prompt handling uses COMPRESSION_SYSTEM/buildCompressionPrompt from ../prompts/compression.js and parseCompressionXml from ../prompts/compression-output.js (used in src/functions/compress.ts)
- parseCompressionScope in src/functions/compression-recovery.ts is imported by src/triggers/compression.ts and src/cli/compression.ts

## Concepts
- compression API endpoints
- compression-state module
- compression recovery
- TypeScript route registration
- agentmemory MCP server

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/summary-recovery.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/observe.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/compression-recovery.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/compress.ts`
- `/Users/davec/MCP_Local/agentmemory/src/triggers/compression.ts`
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`
- `/Users/davec/MCP_Local/agentmemory/src/cli.ts`
- `/Users/davec/MCP_Local/agentmemory/src/cli/compression.ts`

_Importance: 5 · Confidence: 1_
