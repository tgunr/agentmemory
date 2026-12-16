---
type: CommandRun
title: Process enumeration for agentmemory
description: Running ps aux to inspect running agentmemory processes
resource: agentmemory://observation/obs_mxalg50p_b85a4182c8d3
tags: ["process monitoring", "MCP server", "node runtime", "commandrun"]
timestamp: 2026-12-05T15:55:13.897104+00:00
source: agentmemory
session_id: local-6f8a698d48ef5e60fbeb7df972c1463302f6b4f2c90fcd2a473e5f09773261d6
importance: 3
confidence: 1
---
# Summary

The user inspected the system processes to identify running instances of agentmemory. The output shows several active node processes and an 'iii' process, indicating the MCP server and its components are currently operational.

## Facts
- Multiple instances of node /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs are running.
- A process /Users/davec/.local/bin/iii is running with config /Users/davec/MCP_Local/agentmemory/iii-config.yaml.
- Processes include @agentmemory/mcp via npm exec and standalone node scripts.
- Process 4611 (/Users/davec/.local/bin/iii) is consuming 31.9% CPU.

## Concepts
- process monitoring
- MCP server
- node runtime

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 3 · Confidence: 1_
