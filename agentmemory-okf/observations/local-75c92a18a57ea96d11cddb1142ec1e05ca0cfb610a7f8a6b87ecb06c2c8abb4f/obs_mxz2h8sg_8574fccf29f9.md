---
type: CommandRun
title: MCP process tree and host inspection
description: hostname pve, Linux 7.0.14-26-pve x86_64; enumerated running MCP servers
resource: agentmemory://observation/obs_mxz2h8sg_8574fccf29f9
tags: ["MCP server process tree", "ollama router memory usage", "socat proxy ports 9701-9703", "commandrun"]
timestamp: 2026-12-22T18:58:27.136004+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic command listing hostname, kernel, and the MCP process tree. Confirmed six MCP servers are active on host pve, with the ollama-router as the dominant memory consumer (~1GB RSS) and socat-based localhost proxies on ports 9701-9703. Multiple duplicate client instances exist per server, indicating per-session MCP spawning.

## Facts
- Hostname is "pve"; OS is Linux 7.0.14-26-pve x86_64
- Six MCP servers running: docmost-mcp, agentmemory, redmine (red), zen-mcp-server, ollama-router, basic-memory
- ollama-router (python -m ollama_router.server) is the largest consumer at ~1010904KB RSS
- socat proxies bind 127.0.0.1 on ports 9701 (docmost), 9702 (ollama-router), 9703 (zen-mcp-server)
- Multiple duplicate instances of docmost-mcp, agentmemory, and redmine exist (each agent session spawns its own MCP clients)
- All MCP child processes share PPID 2976847 (parent agent process)

## Concepts
- MCP server process tree
- ollama router memory usage
- socat proxy ports 9701-9703

_Importance: 4 · Confidence: 1_
