---
type: CommandRun
title: Search provider.compress usages in agentmemory TypeScript sources
description: grep across ~/MCP_Local/agentmemory/src/ for provider.compress calls and .compress assignments
resource: agentmemory://observation/obs_mwus5i1p_2bfe8a84241e
tags: ["provider.compress abstraction", "TypeScript source grep", "memory compression pipeline", "self-correction retry pattern", "commandrun"]
timestamp: 2026-11-24T14:18:36.061634+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

A grep search located all usages of the provider.compress abstraction across the agentmemory codebase. The results show compression is wired into multiple graph and memory operations, with two wrapper implementations (bounded retry in compress.ts and direct passthrough in summarize.ts) plus a self-correction eval that retries compression. This mapping is useful for tracing where compression behavior is applied and how errors are handled.

## Facts
- Command: grep -rn "provider.compress\|\.compress\s*=" ~/MCP_Local/agentmemory/src/ --include="*.ts" | head -20; exit code 0, no errors, ~179ms
- src/functions/temporal-graph.ts:188 calls provider.compress
- src/functions/query-expansion.ts:87 calls provider.compress
- src/functions/compress.ts:168 wraps compress as (system, user) => bounded(() => provider.compress(system, user))
- src/functions/summarize.ts:321 exposes compress as (system, prompt) => provider.compress(system, prompt)
- src/functions/graph.ts:757 calls provider.compress
- src/functions/consolidate.ts:160 calls provider.compress
- src/functions/sliding-window.ts:169 calls provider.compress
- src/eval/self-correct.ts:18 first attempt and :25 retry both call provider.compress(systemPrompt, userPrompt)

## Concepts
- provider.compress abstraction
- TypeScript source grep
- memory compression pipeline
- self-correction retry pattern

## Files
- `~/MCP_Local/agentmemory/src/functions/temporal-graph.ts`
- `~/MCP_Local/agentmemory/src/functions/query-expansion.ts`
- `~/MCP_Local/agentmemory/src/functions/compress.ts`
- `~/MCP_Local/agentmemory/src/functions/summarize.ts`
- `~/MCP_Local/agentmemory/src/functions/graph.ts`
- `~/MCP_Local/agentmemory/src/functions/consolidate.ts`
- `~/MCP_Local/agentmemory/src/functions/sliding-window.ts`
- `~/MCP_Local/agentmemory/src/eval/self-correct.ts`

_Importance: 2 · Confidence: 1_
