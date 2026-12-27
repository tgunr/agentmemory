---
type: CommandRun
title: Diagnostics show running node dist/index.mjs with repeated compression failures
description: Terminal check of process, stderr log, and file mtime on 2026-08-23
resource: agentmemory://observation/obs_mt5l6u80_c697c29dccb2
tags: ["Node.js process", "OpenAI API error", "circuit breaker", "memory compression", "stderr log diagnostics", "commandrun"]
timestamp: 2026-08-23T09:10:19.772598+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command confirmed that dist/index.mjs is running as PID 79713. The stderr log reveals repeated compression failures caused by OpenAI API returning 404 for model llama3.2:3b, circuit breaker trips, WebSocket errors, and a 120-second request timeout. The final ls command failed because --time-style is not recognized by the local BSD-style ls, preventing a process-start vs file-mtime comparison.

## Facts
- Running process PID 79713 executes node dist/index.mjs
- Stderr log located at /tmp/agentmemory.stderr.log
- Repeated OpenAI API error (404): model 'llama3.2:3b' not found causes compression failures for multiple obsIds
- Circuit breaker open errors occur when compression retries fail
- OTel WebSocket errors appear in stderr
- OpenAI request timed out after 120000ms; suggests setting OPENAI_TIMEOUT_MS or AGENTMEMORY_LLM_TIMEOUT_MS
- Export complete messages show up to 1529 sessions and 15982 observations
- ls --time-style option is unsupported on this system (BSD/macOS ls), so mtime comparison failed

## Concepts
- Node.js process
- OpenAI API error
- circuit breaker
- memory compression
- stderr log diagnostics

## Files
- `dist/index.mjs`
- `/tmp/agentmemory.stderr.log`

_Importance: 5 · Confidence: 1_
