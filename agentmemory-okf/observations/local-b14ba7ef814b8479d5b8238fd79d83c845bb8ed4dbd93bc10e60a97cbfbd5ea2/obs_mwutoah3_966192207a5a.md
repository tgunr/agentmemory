---
type: Search
title: Search found registerCompressFunction call sites in agentmemory/src
description: Pattern search for compression registration and HTTP route handlers across TypeScript files
resource: agentmemory://observation/obs_mwutoah3_966192207a5a
tags: ["code search", "function registration", "MCP SDK server setup", "dependency injection", "HTTP route handlers", "search"]
timestamp: 2026-11-24T15:01:12.327722+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A code search in the agentmemory source tree located the compression function registration path: index.ts imports registerCompressFunction and invokes it with sdk, kv, provider, and metricsStore. Notably, no Express-style app.get/app.post/router handlers matched any TypeScript file, indicating the server exposes functionality through a different mechanism (likely an SDK/MCP registration pattern) rather than Express routes.

## Facts
- Search path: /Users/davec/MCP_Local/agentmemory/src with file_glob *.ts, limit 20
- Pattern: registerCompressFunction|app\.post|app\.get|router\.post|router\.get
- Total matches: 3 (no app.get/app.post/router.get/router.post matches in .ts files)
- /Users/davec/MCP_Local/agentmemory/src/index.ts:48 imports registerCompressFunction from "./functions/compress.js"
- /Users/davec/MCP_Local/agentmemory/src/index.ts:329 calls registerCompressFunction(sdk, kv, provider, metricsStore)
- /Users/davec/MCP_Local/agentmemory/src/functions/compress.ts:52 exports function registerCompressFunction
- Search completed in 51ms with status ok

## Concepts
- code search
- function registration
- MCP SDK server setup
- dependency injection
- HTTP route handlers

## Files
- `/Users/davec/MCP_Local/agentmemory/src/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/compress.ts`

_Importance: 4 · Confidence: 1_
