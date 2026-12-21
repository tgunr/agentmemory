---
type: CommandRun
title: Tailed Hermes gateway log showing restart and sessions
description: Ran sleep 2; tail -5 ~/.hermes/logs/gateway.log, exit code 0
resource: agentmemory://observation/obs_mx8zl9j8_547e5147accc
tags: ["Hermes gateway", "graceful restart", "SIGUSR1", "web search provider", "log monitoring", "commandrun"]
timestamp: 2026-12-04T12:55:35.300433+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

A terminal command tailed the last 5 lines of the Hermes gateway log. The log shows a web search provider registration, successful exec approval prompt sends, and a SIGUSR1-initiated graceful gateway restart with three active chat sessions draining before exit. This confirms the gateway handles reload signals by draining rather than in-process config reload.

## Facts
- Command: sleep 2; tail -5 ~/.hermes/logs/gateway.log
- Web search plus native backend registered WebSearchProvider
- Two exec approval text prompts sent successfully with message IDs dfe085dc... and 0b152195...
- SIGUSR1 received triggering graceful gateway restart (drain active turns, exit, supervisor relaunches)
- 3 active chat sessions waiting during restart, all pid=25990
- Log path: ~/.hermes/logs/gateway.log

## Concepts
- Hermes gateway
- graceful restart
- SIGUSR1
- web search provider
- log monitoring

## Files
- `~/.hermes/logs/gateway.log`

_Importance: 5 · Confidence: 1_
