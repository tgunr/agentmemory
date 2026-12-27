---
type: FileRead
title: Read OpenAI shared URL builder module
description: /Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts lines 105-134
resource: agentmemory://observation/obs_mwuuwm2y_a3d5438ea6cb
tags: ["Azure OpenAI URL construction", "TypeScript API endpoint routing", "fileread"]
timestamp: 2026-11-24T15:35:40.234762+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Read a portion of the OpenAI shared provider module showing URL construction logic for chat and embedding endpoints. The code distinguishes Azure (legacy vs v1) from standard OpenAI-compatible endpoints, and documents authentication header differences. This matters for understanding how the agent memory system routes LLM requests across different providers.

## Facts
- File contains buildChatUrl and buildEmbeddingUrl functions that route to Azure legacy, Azure v1, or standard OpenAI-compatible endpoints based on isAzure and azureStyleOf(baseUrl)
- Azure paths use /chat/completions and /embeddings; non-Azure calls appendOpenAIRoute with those same paths
- Comment notes Azure key-auth uses api-key header while OpenAI-compatible endpoints use Bearer; Azure also accepts Bearer with upstream AAD-auth
- File is 153 lines total, 5556 bytes; read was truncated at offset 105 with hint to continue at offset 135

## Concepts
- Azure OpenAI URL construction
- TypeScript API endpoint routing

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts`

_Importance: 5 · Confidence: 1_
