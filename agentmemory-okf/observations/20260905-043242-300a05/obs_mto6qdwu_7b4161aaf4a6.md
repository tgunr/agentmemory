---
type: Search
title: Search logs for 404 / Session not found; agentmemory livez probe failing
description: ripgrep over ~/.hermes/logs returned only repeated agentmemory proxy fallback warnings
resource: agentmemory://observation/obs_mto6qdwu_7b4161aaf4a6
tags: ["agentmemory MCP livez probe", "InMemoryKV fallback", "HTTP 404 health check", "log searching with ripgrep", "AGENTMEMORY_FORCE_PROXY", "Hermes MCP stderr logs", "search"]
timestamp: 2026-09-05T09:33:14.857204+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 4
confidence: 1
---
# Summary

The agent searched Hermes logs for 404 errors, "Session not found", or "hermes:api" entries. The only hits were thousands of repeated @agentmemory/mcp livez probe failures against http://localhost:3111/agentmemory/livez returning 404, each time falling back to local InMemoryKV. This indicates the agentmemory proxy endpoint is not served at that path (or the service is absent), so memory operations silently degrade to in-process storage unless AGENTMEMORY_FORCE_PROXY=1 is set to suppress the probe.

## Facts
- Command: rg -n "Session not found|404|hermes:api" ~/.hermes/logs 2>/dev/null | tail -n 200 (timeout 60s)
- All matches came from /Users/davec/.hermes/logs/mcp-stderr.log; no "Session not found" or "hermes:api" matches appeared in the output
- Line numbers observed span ~5493078 to ~5493195, indicating high-frequency repeated logging
- Repeated message: [@agentmemory/mcp] livez probe http://localhost:3111/agentmemory/livez -> 404 Not Found; falling back to local InMemoryKV
- Message suggests setting AGENTMEMORY_FORCE_PROXY=1 to skip the probe
- Output was truncated

## Concepts
- agentmemory MCP livez probe
- InMemoryKV fallback
- HTTP 404 health check
- log searching with ripgrep
- AGENTMEMORY_FORCE_PROXY
- Hermes MCP stderr logs

## Files
- `/Users/davec/.hermes/logs/mcp-stderr.log`

_Importance: 4 · Confidence: 1_
