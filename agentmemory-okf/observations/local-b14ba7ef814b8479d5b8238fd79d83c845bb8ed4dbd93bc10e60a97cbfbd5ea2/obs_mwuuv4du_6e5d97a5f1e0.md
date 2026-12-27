---
type: FileRead
title: Read OpenAI shared provider auth helpers
description: Lines 130-153 of _openai-shared.ts
resource: agentmemory://observation/obs_mwuuv4du_6e5d97a5f1e0
tags: ["OpenAI auth headers", "Azure API key authentication", "base URL normalization", "fileread"]
timestamp: 2026-11-24T15:34:30.642619+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The agent read the tail of the OpenAI shared provider module, exposing how authentication headers differ between Azure (api-key header) and standard OpenAI-compatible endpoints (Bearer token), plus base URL normalization that defaults to a constant and trims trailing slashes.

## Facts
- Read file /Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts at offset 130 with limit 30
- File totals: 153 lines, 5556 bytes, not truncated
- buildAuthHeaders(apiKey, isAzure) returns Content-Type plus api-key header for Azure, or Authorization: Bearer for standard OpenAI endpoints
- normalizeBaseUrl(raw) strips trailing slashes and falls back to DEFAULT_OPENAI_BASE_URL when raw is undefined

## Concepts
- OpenAI auth headers
- Azure API key authentication
- base URL normalization

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts`

_Importance: 3 · Confidence: 1_
