---
type: discovery
title: Explored /opt/mcp/ directory structure and mounts
description: Reconnaissance of MCP hosting layout and ZFS mounts
resource: agentmemory://observation/obs_mxud0f5z_ca9f24ea24e4
tags: ["MCP hosting", "ZFS mounts", "directory reconnaissance", "discovery"]
timestamp: 2026-12-19T11:54:27.143757+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

Listed the /opt/mcp/ hosting directory and its agentmemory subfolder, revealing the MCP services layout and a protected env file. Also confirmed ZFS mount topology for beta/alpha datasets.

## Facts
- /opt/mcp/ contains: agentmemory, docmost-mcp, logs, mcp-ollama-router, shared, README.md, MCP-HOSTING.md
- /opt/mcp/agentmemory contains agentmemory.env (mode 600, 295 bytes) and agentmemory-okf/ directory
- System uses ZFS datasets: beta on /beta, alpha on /alpha, plus tank/beta/* and alpha/www, alpha/data/mysql

## Concepts
- MCP hosting
- ZFS mounts
- directory reconnaissance

## Files
- `/opt/mcp/agentmemory/agentmemory.env`
- `/opt/mcp/agentmemory/agentmemory-okf`

_Importance: 2 · Confidence: 1_
