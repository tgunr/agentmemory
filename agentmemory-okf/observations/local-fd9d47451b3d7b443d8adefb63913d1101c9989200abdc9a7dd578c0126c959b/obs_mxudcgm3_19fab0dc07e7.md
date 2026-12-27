---
type: CommandRun
title: Inspect buildCompressionPrompt references in dist and src
description: Located prompt builder in src/prompts/compression.ts and confirmed bundled copies
resource: agentmemory://observation/obs_mxudcgm3_19fab0dc07e7
tags: ["compression prompt", "prompt engineering", "observation compression", "commandrun"]
timestamp: 2026-12-19T12:03:48.891624+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A diagnostic command checked how many times buildCompressionPrompt and COMPRESSION_SYSTEM appear in the bundled dist file and then displayed the source implementation in src/prompts/compression.ts. The function builds a structured observation prompt with truncated tool input/output and optional user/assistant context.

## Facts
- dist/index.mjs contains 2 occurrences of buildCompressionPrompt (at indices 358875 and 381557) and 2 of COMPRESSION_SYSTEM (at 357143 and 382422)
- src/prompts/compression.ts exports buildCompressionPrompt starting at line 31
- Function accepts observation object with hookType, toolName, toolInput, toolOutput, userPrompt, assistantResponse, timestamp
- Prompt includes Timestamp, Hook, Tool, Input (truncated 4000), Output (truncated 4000), User prompt (truncated 2000)

## Concepts
- compression prompt
- prompt engineering
- observation compression

## Files
- `dist/index.mjs`
- `src/prompts/compression.ts`

_Importance: 3 · Confidence: 1_
