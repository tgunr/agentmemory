---
type: FileRead
title: OpenAI provider source read (lines 80-170)
description: Read /Users/davec/MCP_Local/agentmemory/src/providers/openai.ts via read_file tool
resource: agentmemory://observation/obs_mwuuuhs1_6e39373e0362
tags: ["OpenAI API provider", "TypeScript LLM integration", "fetchWithTimeout", "environment variable timeout resolution", "OPENAI_TIMEOUT_MS", "AGENTMEMORY_LLM_TIMEOUT_MS", "fileread"]
timestamp: 2026-11-24T15:34:01.345809+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The agent read lines 80-170 of the OpenAI provider TypeScript file, revealing the LLM request construction, timeout handling, and response parsing logic. This matters because it shows how the agentmemory system calls OpenAI, handles reasoning models, and resolves timeout configuration from environment variables.

## Facts
- File path: /Users/davec/MCP_Local/agentmemory/src/providers/openai.ts
- Read range: lines 80-170, total_lines 170, file_size 6280 bytes
- Code builds a POST request body with model, max_tokens, stream:false, and messages (system + user)
- Supports optional reasoning_effort field in the request body
- Uses fetchWithTimeout with buildAuthHeaders(this.apiKey, this.isAzure)
- Handles OpenAI API errors, abort/timeout errors, length finish_reason, and extracts content or reasoning/reasoning_content from response
- resolveTimeout() reads OPENAI_TIMEOUT_MS, falls back to AGENTMEMORY_LLM_TIMEOUT_MS, then DEFAULT_TIMEOUT_MS
- parsePositiveInt validates env var values with /^\d+$/ regex to avoid silent typos

## Concepts
- OpenAI API provider
- TypeScript LLM integration
- fetchWithTimeout
- environment variable timeout resolution
- OPENAI_TIMEOUT_MS
- AGENTMEMORY_LLM_TIMEOUT_MS

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/openai.ts`

_Importance: 3 · Confidence: 1_
