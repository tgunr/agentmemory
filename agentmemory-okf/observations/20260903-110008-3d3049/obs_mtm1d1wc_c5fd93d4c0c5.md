---
type: CommandRun
title: Checked kilo usage via MCP server
description: POST to localhost:64832/mcp executing JS to read usage status
resource: agentmemory://observation/obs_mtm1d1wc_c5fd93d4c0c5
tags: ["MCP server", "kilo usage tracking", "local script execution", "commandrun"]
timestamp: 2026-09-03T21:27:22.327604+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The agent sent a curl POST request to a local MCP server to execute JavaScript that reads the kilo usage status file. The response shows kilo-auto/frontier has $39.46 remaining of a $68.60 total, with $30.84 already passed.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Tool called: run_javascript via tools/call method
- Script read ~/.hermes/scripts/kilo_usage_status.txt
- Result: kilo-auto/frontier · $39.46 left · Pass $30.84/$68.60
- Exit code: 0, no error

## Concepts
- MCP server
- kilo usage tracking
- local script execution

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 5 · Confidence: 1_
