---
type: CommandRun
title: Extracted compression-related exports from recovery module
description: Ran Python script in /opt/mcp/agentmemory/dist to inspect compression-recovery-BAXxGCnA.mjs exports
resource: agentmemory://observation/obs_mxugs3so_843cdbe996c2
tags: ["module export inspection", "compression recovery", "regex-based symbol extraction", "commandrun"]
timestamp: 2026-12-19T13:39:57.624654+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command executed a Python heredoc script to parse exports from compression-recovery-BAXxGCnA.mjs in /opt/mcp/agentmemory/dist. The script identified compression-related exported symbols, revealing the module's compression dispatch, in-flight tracking, scope parsing, and synthetic compression build functions. This matters for understanding the memory compression recovery mechanism and its exported API surface.

## Facts
- Command ran in /opt/mcp/agentmemory/dist directory
- Python script read compression-recovery-BAXxGCnA.mjs and extracted export names via regex
- Regex filtered exports containing 'ompress' or 'arse' substrings
- Found exports: markCompressionDispatchFailed, compressionRaw, compressionInFlight, needsCompression, registerCompressFunction, pendingCompression, parseCompressionScope, buildSyntheticCompression, parseSentMark
- Command exit code 0, no errors
- Command was flagged for heredoc script execution but auto-approved via saved 'always' approval

## Concepts
- module export inspection
- compression recovery
- regex-based symbol extraction

## Files
- `/opt/mcp/agentmemory/dist/compression-recovery-BAXxGCnA.mjs`

_Importance: 5 · Confidence: 1_
