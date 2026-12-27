---
type: CommandRun
title: Check enabled MCP servers and backend port status
description: Hermes default profile config inspection
resource: agentmemory://observation/obs_mtf40psr_e2d1afed5840
tags: ["MCP servers", "Hermes profile config", "port listening check", "commandrun"]
timestamp: 2026-08-30T01:07:22.391371+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A terminal command parsed the default Hermes profile YAML to list enabled MCP servers, finding agentmemory and context7 enabled. It then verified the backend is still alive by confirming port 3111 is listening via process iii (PID 17629).

## Facts
- Config file: /Users/davec/.hermes/profiles/default/config.yaml
- Enabled mcp_servers: agentmemory, context7
- Port 3111 is listening on 127.0.0.1 by process iii (PID 17629)

## Concepts
- MCP servers
- Hermes profile config
- port listening check

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
