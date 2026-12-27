---
type: Search
title: Search for "read_process_output" returns desktop commander tools
description: mcp tool_search with limit 5; 405 total matches available
resource: agentmemory://observation/obs_mt6y7ujo_d8da265984fd
tags: ["tool_search", "mcp-desktop-commander", "process output reading", "local file analysis via processes", "search"]
timestamp: 2026-08-24T08:02:48.031946+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 3
confidence: 1
---
# Summary

A tool_search for "read_process_output" returned 405 total matches with the top 5 shown. The results indicate mcp-desktop-commander processes are the recommended mechanism for local file analysis, with read_process_output supporting paginated reading of running process output via offset and length parameters.

## Facts
- Search query was "read_process_output"
- Total available matches: 405
- Top match: mcp__desktop_commander__read_process_output — reads output from running process with offset/length pagination
- Second match: mcp__desktop_commander__start_process — starts terminal process, primary tool for local file analysis
- Third match: mcp__desktop_commander__interact_with_process — sends input to running process and receives response
- Other matches: mcp__basic_memory__read_note, mcp__comfyui__stop_comfyui

## Concepts
- tool_search
- mcp-desktop-commander
- process output reading
- local file analysis via processes

_Importance: 3 · Confidence: 1_
