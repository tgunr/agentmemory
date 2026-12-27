---
type: CommandRun
title: Read compression-output.ts XML parser module
description: Terminal cat command displayed TypeScript source for parseCompressionXml
resource: agentmemory://observation/obs_mwuqja6r_0d680b64b73a
tags: ["XML parsing", "TypeScript", "compression output schema", "commandrun"]
timestamp: 2026-11-24T13:33:19.827627+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal command read the TypeScript source file that implements the XML parser for compression output observations. The module validates scalar fields and list fields (facts, concepts, files) against a strict schema, strips reasoning blocks, and returns a structured observation object. This is the reference implementation for the observation format used by the memory compression engine.

## Facts
- Command executed: cat ~/MCP_Local/agentmemory/src/prompts/compression-output.ts
- File implements XML element parsing, XML text validation with entity decoding, and parseCompressionXml function
- SCALARS set includes: type, title, subtitle, narrative, importance
- LISTS mapping: facts->fact, concepts->concept, files->file
- Parser strips think/thought blocks and fenced code blocks before parsing root observation element
- Output was truncated mid-function at the importance scalar parsing logic

## Concepts
- XML parsing
- TypeScript
- compression output schema

## Files
- `~/MCP_Local/agentmemory/src/prompts/compression-output.ts`

_Importance: 4 · Confidence: 1_
