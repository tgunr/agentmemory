---
type: Error
title: Failed patch to kilo.jsonc: old_string "apiKey": "none" not found
description: Attempted to add model reasoning config for FM server; patch did not apply
resource: agentmemory://observation/obs_mujtk7yf_f4afe18654b0
tags: ["JSONC config editing", "patch failure / old_string mismatch", "reasoning_effort rejected by FM server", "Kilo model configuration", "MCP server config", "error"]
timestamp: 2026-09-27T12:53:09.829027+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

The patch to the Kilo configuration file failed because the exact old_string `"apiKey": "none"` could not be located, likely due to formatting or surrounding-context differences. The intent was to disable the SDK's reasoning probe for the FM server by adding `"models": { "system": { "reasoning": false } }` since the FM server rejects `reasoning_effort`. A retry will need a corrected anchor string from the actual file content.

## Facts
- Patch target: /Users/davec/.config/kilo/kilo.jsonc
- old_string was `"apiKey": "none"`; no match found in the file
- new_string intended to add a comment that the FM server rejects `reasoning_effort` and to add `"models": { "system": { "reasoning": false } }` after the apiKey line
- Tool suggested nearby matching sections at lines ~507 (cloudflare MCP server entry), lines 22-26 (models with qwen3-coder, alibayram/smollm3:latest), and lines 944-948 (indexing config with provider kilo, model qwen/qwen3-embedding-4b, vectorStore lancedb)
- File appears to be a large JSONC config (line numbers exceed 900) with MCP servers and model providers

## Concepts
- JSONC config editing
- patch failure / old_string mismatch
- reasoning_effort rejected by FM server
- Kilo model configuration
- MCP server config

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 3 · Confidence: 1_
