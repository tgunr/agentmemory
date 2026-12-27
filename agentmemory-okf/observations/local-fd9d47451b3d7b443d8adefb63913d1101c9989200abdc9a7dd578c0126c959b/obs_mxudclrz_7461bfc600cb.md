---
type: FileRead
title: Read compression prompt template in src/prompts/compression.ts
description: Inspected system prompt and observation-building logic
resource: agentmemory://observation/obs_mxudclrz_7461bfc600cb
tags: ["memory compression", "prompt template", "XML structured output", "fileread"]
timestamp: 2026-12-19T12:03:55.583962+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A terminal command read lines 1-30 and 61-90 of src/prompts/compression.ts to inspect the compression system prompt and observation assembly logic. The file defines the COMPRESSION_SYSTEM prompt and a builder that truncates user/assistant content before compression.

## Facts
- File path: /opt/mcp/agentmemory/src/prompts/compression.ts
- Exports COMPRESSION_SYSTEM constant containing the memory compression engine system prompt
- Prompt mandates exact XML output with tags: type, title, subtitle, facts, narrative, concepts, files, importance
- Observation builder includes user prompt truncated to 2000 chars and assistant response truncated to 4000 chars
- Helper function truncate slices string and appends newline + [...truncated] when exceeding max length
- Command exited successfully with code 0

## Concepts
- memory compression
- prompt template
- XML structured output

## Files
- `/opt/mcp/agentmemory/src/prompts/compression.ts`

_Importance: 2 · Confidence: 1_
