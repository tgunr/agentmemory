---
type: CommandRun
title: MCP run_javascript call fails: execute_shellscript tool unavailable
description: curl POST to local MCP server at http://127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtm17ff3_e28e474acb1d
tags: ["MCP (Model Context Protocol) tools/call", "run_javascript", "execute_shellscript", "BetterTouchTool", "BTT", "commandrun"]
timestamp: 2026-09-03T21:22:59.915075+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal command used curl to send an MCP tools/call request to a local server on port 64832, invoking run_javascript to execute shellscript that would cat ~/.hermes/scripts/kilo_usage_status.txt. The execution returned isError:false but contained an error text stating execute_shellscript is not available, listing the supported tools instead. This reveals a gap between the intended shell execution capability and the actually exposed MCP toolset.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Attempted to run JavaScript calling ai.execute_shellscript to read ~/.hermes/scripts/kilo_usage_status.txt
- Error: Tool 'execute_shellscript' is not available in this chat configuration
- Available tools include run_shell_script, read_file, write_file, run_javascript, web_search, web_fetch, memory_save, memory_recall, etc.
- Exit code 0, no shell-level error; the failure is an application-level MCP tool unavailability

## Concepts
- MCP (Model Context Protocol) tools/call
- run_javascript
- execute_shellscript
- BetterTouchTool
- BTT

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 5 · Confidence: 1_
