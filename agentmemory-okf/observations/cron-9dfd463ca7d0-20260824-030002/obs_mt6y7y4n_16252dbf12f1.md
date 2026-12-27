---
type: discovery
title: Desktop Commander read_process_output tool described
description: tool_describe call for mcp__desktop_commander__read_process_output
resource: agentmemory://observation/obs_mt6y7y4n_16252dbf12f1
tags: ["Desktop Commander", "process output reading", "MCP tool description", "discovery"]
timestamp: 2026-08-24T08:02:52.675965+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 4
confidence: 1
---
# Summary

The agent invoked tool_describe on mcp__desktop_commander__read_process_output to understand its capabilities. The tool reads running process output with pagination, tail support, REPL prompt detection, and output size limits, requiring a pid parameter.

## Facts
- Tool name: mcp__desktop_commander__read_process_output
- Reads output from running processes with file-like pagination (offset, length parameters)
- Required parameter: pid; optional: timeout_ms, offset, length, verbose_timing
- Supports absolute line offsets, negative tail offsets, and waiting for new output on offset=0
- Output protected by fileReadLineLimit (default 1000 lines) to prevent context overflow
- Detects REPL prompts, process completion, and input-waiting states
- Referencable as "DC: ..." or "use Desktop Commander to ..." in instructions

## Concepts
- Desktop Commander
- process output reading
- MCP tool description

## Files
- `mcp__desktop_commander__read_process_output`

_Importance: 4 · Confidence: 1_
