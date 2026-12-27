---
type: CommandRun
title: Checked kilo usage status via MCP server
description: POST to localhost MCP endpoint using run_javascript to read usage file
resource: agentmemory://observation/obs_mtm25mau_9c1d0adc2784
tags: ["MCP server", "shell script execution", "usage monitoring", "commandrun"]
timestamp: 2026-09-03T21:49:35.136425+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command was sent to a local MCP server to run JavaScript that reads the kilo usage status file. The result shows the frontier plan has $36.97 remaining with a pass usage of $33.32 out of $68.60. The command completed successfully with exit code 0.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Executed run_javascript tool which called ai.run_shell_script to cat /Users/davec/.hermes/scripts/kilo_usage_status.txt
- Result: kilo-auto/frontier · $36.97 left · Pass $33.32/$68.60
- Exit code 0, no error returned

## Concepts
- MCP server
- shell script execution
- usage monitoring

## Files
- `/Users/davec/.hermes/scripts/kilo_usage_status.txt`

_Importance: 5 · Confidence: 1_
