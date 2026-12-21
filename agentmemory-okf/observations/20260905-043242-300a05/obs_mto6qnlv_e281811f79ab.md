---
type: CommandRun
title: Hermes logs show repeated 404 from agentmemory livez probe
description: Searched ~/.hermes/logs/*.log for session/not-found/404 patterns via ripgrep
resource: agentmemory://observation/obs_mto6qnlv_e281811f79ab
tags: ["Hermes logs", "404 Not Found", "livez probe", "InMemoryKV fallback", "agentmemory/mcp", "ripgrep log search", "commandrun"]
timestamp: 2026-09-05T09:33:27.421908+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 5
confidence: 1
---
# Summary

A diagnostic ripgrep search over Hermes logs surfaced hundreds of repeated 404 errors from the @agentmemory/mcp livez probe hitting http://localhost:3111/agentmemory/livez. Each failure causes a fallback to local InMemoryKV storage, indicating the remote proxy is unavailable and the system is degrading gracefully to local storage. The AGENTMEMORY_FORCE_PROXY=1 env var can suppress the probe.

## Facts
- Command: rg -n "Session not found|detail.+not found|hermes:api|command.dispatch|ws dispatch|404" ~/.hermes/logs/*.log 2>/dev/null | tail -n 200
- File: /Users/davec/.hermes/logs/mcp-stderr.log, lines ~5493078-5493195+
- Repeated message: livez probe http://localhost:3111/agentmemory/livez -> 404 Not Found; falling back to local InMemoryKV
- Source: [@agentmemory/mcp]
- Hint: set AGENTMEMORY_FORCE_PROXY=1 to skip the probe
- Output was truncated after ~200 lines

## Concepts
- Hermes logs
- 404 Not Found
- livez probe
- InMemoryKV fallback
- agentmemory/mcp
- ripgrep log search

## Files
- `/Users/davec/.hermes/logs/mcp-stderr.log`

_Importance: 5 · Confidence: 1_
