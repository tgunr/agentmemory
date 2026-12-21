---
type: CommandRun
title: Check agentmemory processes and env config
description: Terminal command inspecting running processes and ~/.hermes/.env
resource: agentmemory://observation/obs_mxubolie_5c55e237bf9c
tags: ["process inspection", "agentmemory", "MCP local configuration", "environment variables", "commandrun"]
timestamp: 2026-12-19T11:17:15.878751+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command inspected running processes and environment configuration related to agentmemory. It found two Python worker processes and an iii process using an agentmemory config file, plus a redacted AGENTMEMORY_SECRET in ~/.hermes/.env but no AGENTMEMORY_URL. This helps diagnose how the agentmemory MCP service is running and configured.

## Facts
- Two Python processes (PIDs 20852, 20875) running under /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3
- agentmemory process PID 62674 running /Users/davec/.local/bin/iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- ~/.hermes/.env line 488 contains AGENTMEMORY_SECRET (redacted); no AGENTMEMORY_URL variable present
- Command completed successfully in 126ms with exit code 0

## Concepts
- process inspection
- agentmemory
- MCP local configuration
- environment variables

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
