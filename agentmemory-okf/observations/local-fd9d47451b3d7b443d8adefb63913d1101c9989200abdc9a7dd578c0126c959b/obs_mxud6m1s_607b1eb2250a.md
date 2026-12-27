---
type: CommandRun
title: Found compressWithRetry implementation in agentmemory eval harness
description: Grep of /opt/mcp/agentmemory/src for compressWithRetry
resource: agentmemory://observation/obs_mxud6m1s_607b1eb2250a
tags: ["memory compression", "retry loop", "validator function", "TypeScript", "eval harness", "commandrun"]
timestamp: 2026-12-19T11:59:16.000173+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A grep in the agentmemory repository located the compressWithRetry helper used by the evaluation harness for self-correction of compressed memory. The function wraps a single compression call with a bounded retry loop that strengthens the system prompt on failure. This is useful for understanding how eval pipelines handle invalid compressed output.

## Facts
- Function compressWithRetry is defined in src/eval/self-correct.ts at line 11 within /opt/mcp/agentmemory
- Signature accepts a MemoryProvider, systemPrompt, userPrompt, a validator function, and maxRetries defaulting to 1
- First attempt calls provider.compress(systemPrompt, userPrompt) and validates the result; a valid result returns immediately with retried false
- On invalid output it retries up to maxRetries times, appending STRICTER_SUFFIX to the systemPrompt on each attempt
- Return type is the validation result plus a boolean retried flag indicating whether any retry occurred

## Concepts
- memory compression
- retry loop
- validator function
- TypeScript
- eval harness

## Files
- `/opt/mcp/agentmemory/src/eval/self-correct.ts`

_Importance: 3 · Confidence: 1_
