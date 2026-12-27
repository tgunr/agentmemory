---
type: CommandRun
title: Backend health check shows agentmemory disabled
description: Terminal probe of localhost:3111 and config flag before fix
resource: agentmemory://observation/obs_mtf40bwu_a4c79b8a365c
tags: ["MCP server configuration", "backend health check", "YAML config", "agentmemory", "commandrun"]
timestamp: 2026-08-30T01:07:04.395294+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A terminal command probed the local backend at port 3111, which responded with HTTP 404 to the root path, confirming the server is running. The /health endpoint returned nothing visible. The agentmemory MCP server is currently disabled (False) in the Hermes default config YAML, indicating this is a pre-fix diagnostic before enabling the service.

## Facts
- GET http://localhost:3111/ returned HTTP 404, confirming the backend is running
- curl to http://localhost:3111/health returned no visible output
- agentmemory MCP server enabled flag is False in config
- Config file: /Users/davec/.hermes/profiles/default/config.yaml

## Concepts
- MCP server configuration
- backend health check
- YAML config
- agentmemory

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
