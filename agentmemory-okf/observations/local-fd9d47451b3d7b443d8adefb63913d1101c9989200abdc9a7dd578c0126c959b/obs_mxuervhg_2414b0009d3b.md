---
type: CommandRun
title: Located parseCompressionXml function definition
description: Terminal search in /opt/mcp/agentmemory
resource: agentmemory://observation/obs_mxuervhg_2414b0009d3b
tags: ["XML parsing", "compression output", "TypeScript exports", "commandrun"]
timestamp: 2026-12-19T12:43:47.620657+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command combining a Node.js inline script and grep to locate the parseCompressionXml function. It confirmed the function exists both in the bundled dist/index.mjs at a specific byte offset and as an exported TypeScript function on line 46 of the source file.

## Facts
- parseCompressionXml is found at index 361732 in dist/index.mjs
- export function parseCompressionXml(response: string) is declared on line 46 of src/prompts/compression-output.ts
- Command completed successfully in 233ms

## Concepts
- XML parsing
- compression output
- TypeScript exports

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`
- `/opt/mcp/agentmemory/src/prompts/compression-output.ts`

_Importance: 3 · Confidence: 1_
