---
type: CommandRun
title: Tool usage verification script output
description: Ran /tmp/hermes-verify-used.py to summarize tool calls across 145 dumps
resource: agentmemory://observation/obs_muqig8vs_718200fc77a9
tags: ["tool call frequency analysis", "MCP server usage statistics", "hermes verification script", "commandrun"]
timestamp: 2026-10-02T05:16:31.860889+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

A verification script analyzed 145 tool dump files and produced frequency statistics. Terminal dominated usage with 597 calls, followed by file reading and searching. MCP server interactions mirrored the tool usage patterns, confirming read/search/write activity across the system.

## Facts
- 145 dumps analyzed for tool call statistics
- Most called tool: terminal with 597 calls
- Second most called: read_file with 152 calls
- Third most called: search_files with 121 calls
- Other notable calls: patch (61), skill_view (59), execute_code (51), tool_call (50), write_file (40)
- MCP-server touched: read (152), search (121), skill (78), tool (56), execute (51), write (40)
- Exit code was 0 with no errors

## Concepts
- tool call frequency analysis
- MCP server usage statistics
- hermes verification script

## Files
- `/tmp/hermes-verify-used.py`

_Importance: 3 · Confidence: 1_
