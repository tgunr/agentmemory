---
type: FileRead
title: OpenWarp MCP server configuration
description: /Users/davec/.openwarp/mcp.json
resource: agentmemory://observation/obs_mufzbyj6_c5bdc79a3b86
tags: ["MCP server configuration", "OpenWarp", "Qdrant vector store", "fileread"]
timestamp: 2026-09-24T20:23:37.358950+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

Read the OpenWarp MCP configuration to inspect registered MCP servers and their endpoints. The file lists many local/remote MCP servers including multiple Qdrant instances and Redmine, with API credentials present in env blocks (redacted).

## Facts
- Config file at /Users/davec/.openwarp/mcp.json defines mcpServers object
- Servers configured: unified-registry-manager, context7, browser-tools, sequentialthinking, puppeteer, brave-search, basic-memory, qdrant, apple-mcp, macos-server, pal, desktop-commander, qdrant-memory, qdrant-multi, redmine-mcp-server (output truncated)
- qdrant server points at http://10.1.2.1:6333 with Ollama embeddings at localhost:11434 (nomic-embed-text:latest), collection "memories"
- qdrant-memory and qdrant-multi point at http://pve.local:6333, collection "memories"
- redmine-mcp-server points at http://pve.local:3000
- pal server uses uvx from BeehiveInnovations/pal-mcp-server with DEFAULT_MODEL "auto"
- Several servers store API keys in env fields (brave-search, qdrant, pal, qdrant-multi, redmine); values redacted

## Concepts
- MCP server configuration
- OpenWarp
- Qdrant vector store

## Files
- `/Users/davec/.openwarp/mcp.json`

_Importance: 3 · Confidence: 1_
