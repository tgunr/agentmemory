---
type: Search
title: Searched provider files for OpenAI references
description: search_files with pattern openai|OpenAIProvider in *.ts under /Users/davec/MCP_Local/agentmemory/src/providers
resource: agentmemory://observation/obs_mwuuslew_7bdf1b58f069
tags: ["file search", "OpenAI provider", "TypeScript", "search"]
timestamp: 2026-11-24T15:32:32.744264+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

A file search was executed to locate TypeScript files referencing OpenAI or OpenAIProvider in the providers directory. The search returned 10 matches across files including embedding/index.ts and _openai-shared.ts, revealing the OpenAI embedding provider import, a case switch for "openai", default base URL constants, and Azure OpenAI hostname detection logic.

## Facts
- Tool: search_files, status ok, duration 766ms
- Search path: /Users/davec/MCP_Local/agentmemory/src/providers, glob: *.ts, limit: 10
- Pattern matched: openai|OpenAIProvider, total_count: 10
- Matches in embedding/index.ts: import OpenAIEmbeddingProvider from "./openai.js", case "openai"
- Matches in _openai-shared.ts: DEFAULT_OPENAI_BASE_URL constant, Azure hostname detection logic

## Concepts
- file search
- OpenAI provider
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts`

_Importance: 3 · Confidence: 1_
