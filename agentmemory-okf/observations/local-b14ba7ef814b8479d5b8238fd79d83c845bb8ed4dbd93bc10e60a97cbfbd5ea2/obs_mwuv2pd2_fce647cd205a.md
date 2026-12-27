---
type: FileRead
title: Read fetch provider with bounded retry logic
description: Post-tool output from reading _fetch.ts
resource: agentmemory://observation/obs_mwuv2pd2_fce647cd205a
tags: ["bounded retry with total budget cap", "fetchWithTimeout", "AbortSignal timeout and cancellation", "Retry-After header parsing", "fileread"]
timestamp: 2026-11-24T15:40:24.422592+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

Read the _fetch.ts provider file which implements fetchWithTimeout with bounded retries for transient errors (429, 503), Retry-After header parsing, and a hard total budget cap to prevent exceeding the iii invocation timeout. The sleep function is abort-aware via AbortSignal. This is utility infrastructure for resilient LLM fetch calls.

## Facts
- File path: /Users/davec/MCP_Local/agentmemory/src/providers/_fetch.ts
- Tool: read_file, status: ok, duration: 40ms, no error
- MAX_ATTEMPTS = 3 (initial + retries), MAX_RETRY_DELAY_MS = 5000
- HARD_BUDGET_CAP_MS = 170000 to stay under iii 180s invocation timeout
- RETRY_STATUS retries on HTTP 429 and 503 only
- fetchWithTimeout uses AGENTMEMORY_LLM_TIMEOUT_MS env var, default 60000ms
- parseRetryAfter supports integer-seconds and HTTP-date Retry-After header forms
- AbortSignal.timeout and AbortSignal.any used for cancellation and deadline enforcement

## Concepts
- bounded retry with total budget cap
- fetchWithTimeout
- AbortSignal timeout and cancellation
- Retry-After header parsing

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/_fetch.ts`

_Importance: 4 · Confidence: 1_
