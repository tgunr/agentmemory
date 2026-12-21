---
type: file_write
title: Wrote hermes-verify-used.py traffic analysis script
description: Created utility to identify actually-called tools/MCP servers from captured request dumps
resource: agentmemory://observation/obs_muqig6zc_3a58bf513a7c
tags: ["MCP server detection", "hermes session dumps", "tool call analysis", "Python script", "file_write"]
timestamp: 2026-10-02T05:16:29.397565+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A Python verification script was written to /tmp/hermes-verify-used.py. It scans captured hermes session request dumps, tallies which tools were actually invoked via tool_calls and tool result messages, and summarizes MCP server prefixes touched. The write succeeded with lint passing.

## Facts
- Script written to /tmp/hermes-verify-used.py (resolved: /private/tmp/hermes-verify-used.py)
- 1114 bytes written; directories created; file verified; lint status ok
- Script reads ~/.hermes/sessions/request_dump_*.json files and counts tool_calls and tool results
- Reports top 30 called tools and MCP server prefixes touched (mcp__, Homebrew, git_, brew_, or underscore-containing names)

## Concepts
- MCP server detection
- hermes session dumps
- tool call analysis
- Python script

## Files
- `/private/tmp/hermes-verify-used.py`

_Importance: 4 · Confidence: 1_
