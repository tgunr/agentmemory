---
type: CommandRun
title: Export lookup in compression-recovery MJS returned None
description: Python heredoc script searched /opt/mcp/agentmemory/dist/compression-recovery-BAXxGCnA.mjs for three named exports
resource: agentmemory://observation/obs_mxugsayd_041637955f45
tags: ["ES module named exports", "regex export parsing", "heredoc script execution", "commandrun"]
timestamp: 2026-12-19T13:40:06.901472+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A Python script executed via terminal heredoc inspected an ES module file for three specific named exports. All lookups returned None, indicating the symbols are either not exported or use a different export syntax than the regex expected. The command completed successfully but produced no matches.

## Facts
- Tool: terminal; command ran python3 heredoc reading compression-recovery-BAXxGCnA.mjs
- Target exports: parseCompressionXml, buildCompressionPrompt, COMPRESSION_SYSTEM
- All three exports returned None; regex did not find matching named exports with aliases
- Exit code 0, duration 336ms, no error; command auto-approved via saved 'always' approval

## Concepts
- ES module named exports
- regex export parsing
- heredoc script execution

## Files
- `/opt/mcp/agentmemory/dist/compression-recovery-BAXxGCnA.mjs`

_Importance: 5 · Confidence: 1_
