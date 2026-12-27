---
type: CommandRun
title: Read process output returned no new lines
description: post_tool_call hook for mcp__desktop_commander__read_process_output
resource: agentmemory://observation/obs_mt74aqi1_7dbd217dd26c
tags: ["process output monitoring", "desktop commander MCP", "commandrun"]
timestamp: 2026-08-24T10:53:00.454992+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 2
confidence: 1
---
# Summary

The post_tool_call hook captured the result of reading process output for PID 43830. Zero new lines were available, leaving the total at 6 lines, indicating no additional output was produced in the requested range.

## Facts
- Tool: mcp__desktop_commander__read_process_output
- PID: 43830
- Offset: 0
- Timeout: 280000 ms
- New lines read: 0
- Total lines: 6

## Concepts
- process output monitoring
- desktop commander MCP

_Importance: 2 · Confidence: 1_
