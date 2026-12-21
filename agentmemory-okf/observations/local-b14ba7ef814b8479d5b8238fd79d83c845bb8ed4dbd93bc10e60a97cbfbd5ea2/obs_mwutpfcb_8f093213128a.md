---
type: Search
title: Search compression/retry in agentmemory TS source
description: Search of /Users/davec/MCP_Local/agentmemory/src with glob *.ts, limit 20
resource: agentmemory://observation/obs_mwutpfcb_8f093213128a
tags: ["memory compression", "zero-LLM compression", "LLM provider configuration", "telemetry metrics", "AGENTMEMORY_AUTO_COMPRESS", "search"]
timestamp: 2026-11-24T15:02:05.291599+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 2
confidence: 1
---
# Summary

A search across TypeScript files in agentmemory located multiple references to LLM-backed and zero-LLM memory compression. The results clarify default behavior, cost tradeoffs, telemetry metric names, and environment controls for auto compression.

## Facts
- Search tool call used path /Users/davec/MCP_Local/agentmemory/src, pattern compression/retry|compression, file_glob *.ts, limit 20, and returned total_count 20.
- Matches include /Users/davec/MCP_Local/agentmemory/src/config.ts lines 138-154 about background compression costs: ~$5/35h on claude-sonnet-4 vs ~$0.46/35h on deepseek-v4-pro for the same compression.
- Config lines 212, 279, 338, and 589-591 indicate that if keys exist but no LLM provider is chosen, agentmemory sends nothing to an LLM provider until one is chosen and suggests adding AGENTMEMORY_LLM_PROVIDER=${withKey[0]} to the env file; it runs zero-LLM by default with no session content sent to an LLM, maps compressionModel from provider.model, and per-observation LLM compression is OFF by default as of 0.8.8.
- Telemetry setup in /Users/davec/MCP_Local/agentmemory/src/telemetry/setup.ts defines compressionSuccess, compressionFailure, and compressionLatency and metrics compression.success, compression.failure, and compression.latency_ms.
- Index warnings at lines 381 and 385 say AGENTMEMORY_AUTO_COMPRESS=true sends every PostToolUse observation to the LLM provider for compression and spends API tokens proportional to session tool-use frequency; default is OFF with zero-LLM synthetic compression.
- /Users/davec/MCP_Local/agentmemory/src/functions/flow-compress.ts line 123 formats errors as compression failed: ${String(err)}.
- /Users/davec/MCP_Local/agentmemory/src/functions/status.ts lines 146 and 158 explain that compression uses the LLM provider and suggest checking the provider key and model or setting AGENTMEMORY_AUTO_COMPRESS=false to use zero-LLM compression.

## Concepts
- memory compression
- zero-LLM compression
- LLM provider configuration
- telemetry metrics
- AGENTMEMORY_AUTO_COMPRESS

## Files
- `/Users/davec/MCP_Local/agentmemory/src/config.ts`
- `/Users/davec/MCP_Local/agentmemory/src/telemetry/setup.ts`
- `/Users/davec/MCP_Local/agentmemory/src/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/flow-compress.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/status.ts`

_Importance: 2 · Confidence: 1_
