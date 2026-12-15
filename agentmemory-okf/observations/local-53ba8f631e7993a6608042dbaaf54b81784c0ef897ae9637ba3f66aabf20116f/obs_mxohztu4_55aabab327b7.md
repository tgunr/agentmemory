---
type: CommandRun
title: Disk Usage Analysis of MCP_Local and data directories
description: Summary of storage consumption in home-relative directories
resource: agentmemory://observation/obs_mxohztu4_55aabab327b7
tags: ["disk usage analysis", "storage management", "du command", "commandrun"]
timestamp: 2026-12-15T09:27:20.524158+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The agent executed a Python script to perform a disk usage analysis of the 'MCP_Local' and 'data' directories. This provides visibility into large storage consumers like turboquant-mlx and various memory/log stores.

## Facts
- turboquant-mlx and turboquant-mlx-work consume the most space (16G and 18G respectively)
- agentmemory directory is significant in both MCP_Local (2.9G) and data (663M)
- hermes-okf in data directory occupies 3.1G
- command used du -sh via a Python subprocess to iterate through directories

## Concepts
- disk usage analysis
- storage management
- du command

## Files
- `~/MCP_Local`
- `~/data`

_Importance: 3 · Confidence: 1_
