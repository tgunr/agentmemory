---
type: CommandRun
title: Kilo usage status fetched via local MCP run_javascript
description: Terminal command called a local MCP server to read a usage status file.
resource: agentmemory://observation/obs_mtm19v4i_3d452d67be67
tags: ["MCP JSON-RPC tools/call", "run_javascript tool", "shell script execution", "Kilo usage monitoring", "commandrun"]
timestamp: 2026-09-03T21:24:53.581595+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A local MCP call was used to read Kilo usage status from a script file. The returned summary shows a remaining balance and pass usage for the kilo-auto/frontier entry, useful for tracking account/plan consumption.

## Facts
- Posted a JSON-RPC tools/call request to http://127.0.0.1:64832/mcp using an existing MCP session ID and the run_javascript tool.
- The JavaScript invoked ai.run_shell_script to run cat ~/.hermes/scripts/kilo_usage_status.txt with stderr redirected to stdout.
- Tool output reported: kilo-auto/frontier · $39.46 left · Pass $30.84/$68.60.
- Command exited with code 0 and no error.

## Concepts
- MCP JSON-RPC tools/call
- run_javascript tool
- shell script execution
- Kilo usage monitoring

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 2 · Confidence: 1_
