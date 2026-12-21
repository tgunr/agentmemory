---
type: FileRead
title: Read MCP server config entries in ~/.hermes/config.yaml
description: Lines 585-604 of a 1349-line YAML config
resource: agentmemory://observation/obs_mwzg7g18_dfc79202de0b
tags: ["MCP server configuration", "YAML config", "ollama-router", "paypal MCP", "puppeteer MCP", "fileread"]
timestamp: 2026-11-27T20:43:02.252798+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 2
confidence: 1
---
# Summary

A file read returned a partial view of the MCP server configuration near lines 585-604. The captured entries show several servers disabled, including ollama-router, paypal, and puppeteer. The truncation means later config sections still need another read for full context.

## Facts
- ollama-router is disabled and uses /opt/homebrew/Caskroom/miniconda/base/bin/python3 with args -m ollama_router.server
- ollama-router env sets OLLAMA_HOST to http://localhost:11434 and PYTHONPATH to /Users/davec/MCP_Local/mcp-ollama-router/src
- paypal is disabled, uses oauth auth, and points to https://mcp.paypal.com/sse
- puppeteer is disabled and runs npx -y @modelcontextprotocol/server-puppeteer
- The file has 1349 total lines and 33375 bytes; this read showed lines 585-604 and was truncated, with offset=605 to continue

## Concepts
- MCP server configuration
- YAML config
- ollama-router
- paypal MCP
- puppeteer MCP

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
