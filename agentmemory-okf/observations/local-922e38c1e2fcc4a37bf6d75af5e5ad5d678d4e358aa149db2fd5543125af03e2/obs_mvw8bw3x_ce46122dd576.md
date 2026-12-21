---
type: CommandRun
title: Inspected Hermes agent logs for kilo-auto/efficient model context issues
description: Ran terminal command to list logs and grep context-related entries for model kilo-auto/efficient
resource: agentmemory://observation/obs_mvw8bw3x_ce46122dd576
tags: ["LLM model context window", "stream timeout and connection kill", "log analysis", "kilo-auto/efficient", "gateway context warming", "commandrun"]
timestamp: 2026-10-31T09:59:31.912967+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

A terminal command listed recent Hermes log files and grep'd for context mentions of model kilo-auto/efficient. Results show the model's context is configured to warm to 1,000,000 tokens, yet on Oct 28 two long-context streams (~212k and ~284k tokens) exceeded the 300s stale threshold and were killed, indicating possible streaming failures under long-context load despite the high configured limit.

## Facts
- Hermes agent located at /Users/davec/.hermes/hermes-agent
- Log files stored in ~/.hermes/logs/ including agent.log, gui.log, gateway.log, gateway.error.log, errors.log, webui.log, desktop.log, mcp-stderr.log, tui_gateway_crash.log
- Model kilo-auto/efficient context warmed to 1,000,000 tokens (config) on multiple dates from Oct 10-30, 2026
- On 2026-10-28, two streams for kilo-auto/efficient went stale past 300s threshold with contexts ~212,710 and ~284,376 tokens; connections were killed
- Warnings logged in agent.chat_completion_helpers; warming logs in gateway.run

## Concepts
- LLM model context window
- stream timeout and connection kill
- log analysis
- kilo-auto/efficient
- gateway context warming

## Files
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/gateway.log`
- `~/.hermes/logs/gui.log`
- `~/.hermes/logs/gateway.error.log`
- `~/.hermes/logs/errors.log`
- `~/.hermes/logs/webui.log`
- `~/.hermes/logs/desktop.log`
- `~/.hermes/logs/mcp-stderr.log`
- `~/.hermes/logs/tui_gateway_crash.log`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
