---
type: Search
title: Search for buildAuthHeaders across provider TypeScript files
description: post_tool_call hook result from search_files in agentmemory project
resource: agentmemory://observation/obs_mwuuuoy1_544b9b934a16
tags: ["buildAuthHeaders", "OpenAI provider", "authentication headers", "TypeScript", "search"]
timestamp: 2026-11-24T15:34:10.633570+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A search_files operation located the buildAuthHeaders function definition and its usages within the OpenAI provider code. The function is shared via _openai-shared.ts and consumed by both the main openai.ts and embedding/openai.ts providers, indicating a shared authentication header construction pattern for OpenAI API requests.

## Facts
- Searched *.ts files under /Users/davec/MCP_Local/agentmemory/src/providers for pattern "buildAuthHeaders"
- Found 5 matches across 3 files: openai.ts, _openai-shared.ts, and embedding/openai.ts
- buildAuthHeaders is defined at line 135 in _openai-shared.ts
- It is imported and used at line 98 in openai.ts and line 69 in embedding/openai.ts (both passing this.apiKey and this.isAzure)
- Search completed successfully in 1372ms with no errors

## Concepts
- buildAuthHeaders
- OpenAI provider
- authentication headers
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/openai.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/openai.ts`

_Importance: 5 · Confidence: 1_
