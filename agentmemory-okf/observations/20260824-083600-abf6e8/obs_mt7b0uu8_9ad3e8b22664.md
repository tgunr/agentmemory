---
type: Error
title: Web search failed due to rate limiting
description: Attempt to research Qwen3-14B configuration
resource: agentmemory://observation/obs_mt7b0uu8_9ad3e8b22664
tags: ["web search error", "rate limiting", "Qwen3-14B", "rope_scaling", "max_position_embeddings", "error"]
timestamp: 2026-08-24T14:01:16.828236+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 1
confidence: 1
---
# Summary

An attempt to find technical specifications for the Qwen3-14B model failed because the web search tool encountered rate limiting and configuration issues with the fallback search provider. This prevented the retrieval of context length and RoPE scaling parameters.

## Facts
- Query: "Qwen3-14B huggingface config max_position_embeddings rope_scaling context length"
- Brave Search returned HTTP 429 error
- Keyless Exa search failed due to unrecognized MCP response shape

## Concepts
- web search error
- rate limiting
- Qwen3-14B
- rope_scaling
- max_position_embeddings

_Importance: 1 · Confidence: 1_
