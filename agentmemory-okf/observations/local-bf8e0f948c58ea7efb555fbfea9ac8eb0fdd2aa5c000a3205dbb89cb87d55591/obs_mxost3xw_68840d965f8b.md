---
type: CommandRun
title: Inspect Codex configuration
description: Reading ~/.codex/config.toml to check MCP server setups
resource: agentmemory://observation/obs_mxost3xw_68840d965f8b
tags: ["MCP servers", "Model Context Protocol", "Qdrant", "Ollama", "config.toml", "embedding service", "commandrun"]
timestamp: 2026-12-15T14:30:02.804514+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to view specific lines of the Codex configuration file. This revealed the connection details and environment variables for Qdrant and Ollama MCP servers.

## Facts
- Qdrant MCP server is configured using npx and better-qdrant-mcp-server
- Qdrant is hosted at http://10.1.2.1:6333
- Embedding service is set to ollama with model nomic-embed-text:latest
- Ollama endpoint is http://localhost:11434
- mcp-ollama server is also configured via @modelcontextprotocol/server-ollama

## Concepts
- MCP servers
- Model Context Protocol
- Qdrant
- Ollama
- config.toml
- embedding service

## Files
- `~/.codex/config.toml`

_Importance: 4 · Confidence: 1_
