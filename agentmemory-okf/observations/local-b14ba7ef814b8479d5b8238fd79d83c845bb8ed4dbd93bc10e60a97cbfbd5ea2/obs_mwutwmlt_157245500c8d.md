---
type: FileRead
title: Read memory compression TypeScript module
description: POST_TOOL_CALL hook output from read_file on compress.ts
resource: agentmemory://observation/obs_mwutwmlt_157245500c8d
tags: ["memory compression", "observation compression", "TypeScript", "fileread"]
timestamp: 2026-11-24T15:07:41.297322+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

The agent read the compress.ts source file, which implements the memory compression engine for the AI coding agent. The file handles observation compression, deduplication via active compression tracking, search indexing, and quality scoring. This matters because it is the core module responsible for compressing raw observations into compressed memories stored in the KV state.

## Facts
- Tool: read_file, path: /Users/davec/MCP_Local/agentmemory/src/functions/compress.ts
- Status: ok, duration_ms: 179, no error
- File exports COMPRESSION_TIMEOUT_MS = 60_000
- Exports types CompressRequest and CompressResult
- Exports function compressionInFlight(kv, sessionId, observationId)
- Exports function registerCompressFunction(sdk, kv, provider, metricsStore?)
- Imports modules for search, eval, privacy, state, prompts, and logger

## Concepts
- memory compression
- observation compression
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/compress.ts`

_Importance: 5 · Confidence: 1_
