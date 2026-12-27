---
type: CommandRun
title: Inspected agentmemory directory layout
description: Checked /opt/mcp/agentmemory for data, dist, src, and iii-config.yaml
resource: agentmemory://observation/obs_mxud0kpi_c2a6a1f031de
tags: ["agentmemory", "filesystem inspection", "MCP server storage", "shell command", "commandrun"]
timestamp: 2026-12-19T11:54:34.326579+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A filesystem inspection of the agentmemory installation showed compiled/dist and source directories plus configuration, but no data directory. This is useful for determining where agentmemory stores runtime data and whether a data path needs to be created or configured.

## Facts
- /opt/mcp/agentmemory contains dist, iii-config.yaml, and src.
- /opt/mcp/agentmemory/data does not exist; the ls command reported “No such file or directory”.
- The terminal command exited with code 0 and had no error message.

## Concepts
- agentmemory
- filesystem inspection
- MCP server storage
- shell command

## Files
- `/opt/mcp/agentmemory/iii-config.yaml`

_Importance: 2 · Confidence: 1_
