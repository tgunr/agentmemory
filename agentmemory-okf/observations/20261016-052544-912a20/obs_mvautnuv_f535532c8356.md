---
type: CommandRun
title: Multi-instance Kilo app launch test via Python script
description: Executed /tmp/kilox/second.py to launch and log two Kilo instances
resource: agentmemory://observation/obs_mvautnuv_f535532c8356
tags: ["multi-instance testing", "Kilo desktop application", "MCP server endpoint", "macOS `open -na` new instance launch", "commandrun"]
timestamp: 2026-10-16T10:58:16.705212+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

A Python test script was executed to verify multi-instance behavior of the Kilo desktop application. It launched two instances, confirmed the first was ready in about 1 second, and captured the second instance's boot sequence showing pid 28965, feature initialization, and an MCP endpoint on port 59999. The second instance shares a notebook runtime daemon with the first.

## Facts
- Script /tmp/kilox/second.py created and run with python3
- First Kilo instance pid 28939 became ready after 1.0s
- Second instance launched via `open -na Kilo`, assigned pid 28965
- Kilo version 0.1.12, packaged=true, platform=darwin, arch=arm64
- Agent tool MCP endpoint listening on http://127.0.0.1:59999/mcp
- Second instance reuses existing notebook runtime daemon on shared endpoint
- Logs written to ~/Library/Logs/Kilo/main.log

## Concepts
- multi-instance testing
- Kilo desktop application
- MCP server endpoint
- macOS `open -na` new instance launch

## Files
- `/tmp/kilox/second.py`
- `~/Library/Logs/Kilo/main.log`

_Importance: 5 · Confidence: 1_
