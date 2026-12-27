---
type: FileRead
title: Read self-correct.ts retry compression validator
description: Evaluation helper for retrying memory compression outputs until a validator passes
resource: agentmemory://observation/obs_mwuujlry_e6a3cc7e9a17
tags: ["TypeScript", "retry wrapper", "response validation", "MemoryProvider compress", "stricter prompt suffix", "XML format compliance", "fileread"]
timestamp: 2026-11-24T15:25:33.310560+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 2
confidence: 1
---
# Summary

The read inspected an evaluation helper for self-correcting memory compression outputs. It implements a bounded retry loop that validates model responses against a supplied validator and re-prompts with a stricter XML-format instruction when validation fails.

## Facts
- Read /Users/davec/MCP_Local/agentmemory/src/eval/self-correct.ts with read_file; status ok, no error, duration 21 ms.
- File contains 34 lines and is 1073 bytes; not truncated and not binary.
- Defines a ValidationResult type as a union of valid true with data T or valid false with optional errors string array.
- Exports async generic compressWithRetry that accepts a MemoryProvider, systemPrompt, userPrompt, a validator, and maxRetries defaulting to 1; it returns a ValidationResult plus a retried boolean.
- It first calls provider.compress and validates the result; if valid it returns retried false, otherwise it retries up to maxRetries with STRICTER_SUFFIX appended to the systemPrompt.
- STRICTER_SUFFIX tells the model its previous response was invalid and that output must strictly follow the required XML format with every required field present and valid.
- If all retries fail it still returns the last validation result with retried true.

## Concepts
- TypeScript
- retry wrapper
- response validation
- MemoryProvider compress
- stricter prompt suffix
- XML format compliance

## Files
- `/Users/davec/MCP_Local/agentmemory/src/eval/self-correct.ts`

_Importance: 2 · Confidence: 1_
