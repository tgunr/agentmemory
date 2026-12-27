---
type: CommandRun
title: Read compression engine source prompt file
description: Executed cat on compression.ts via terminal tool
resource: agentmemory://observation/obs_mwuqjesu_b0fd74efc509
tags: ["memory compression engine", "system prompt", "TypeScript", "buildCompressionPrompt", "commandrun"]
timestamp: 2026-11-24T13:33:25.806621+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A terminal command read the first 80 lines of the memory compression engine's system prompt source file. The file contains the COMPRESSION_SYSTEM template and the buildCompressionPrompt function that assembles observations into prompts for the compression engine. This matters because it reveals the exact instructions and data structure used to generate structured memory observations.

## Facts
- Command: cat ~/MCP_Local/agentmemory/src/prompts/compression.ts | head -80
- Tool: terminal, exit_code: 0, status: ok, duration_ms: 76
- File defines COMPRESSION_SYSTEM constant and buildCompressionPrompt function in TypeScript
- buildCompressionPrompt accepts hookType, toolName, toolInput, toolOutput, userPrompt, assistantResponse, and timestamp fields
- Output was JSON-wrapped by the terminal tool with an inner output field containing the file contents

## Concepts
- memory compression engine
- system prompt
- TypeScript
- buildCompressionPrompt

## Files
- `~/MCP_Local/agentmemory/src/prompts/compression.ts`

_Importance: 3 · Confidence: 1_
