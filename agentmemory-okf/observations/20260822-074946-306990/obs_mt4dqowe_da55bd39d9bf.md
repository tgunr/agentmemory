---
type: CommandRun
title: Probed agentmemory MCP server REST API and standalone entrypoint
description: localhost:3111 health check, standalone.mjs --help, config lookup, directory listing
resource: agentmemory://observation/obs_mt4dqowe_da55bd39d9bf
tags: ["MCP server", "agentmemory", "standalone.mjs", "REST API health check", "commandrun"]
timestamp: 2026-08-22T12:54:02.891682+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

Ran diagnostics to determine what the agentmemory MCP server exposes. The REST API on port 3111 is not responding, and the standalone.mjs entrypoint only prints a startup banner before timing out, indicating it runs as a long-lived MCP process rather than a CLI with --help. No active configuration file was found, only .env.example.

## Facts
- curl to http://localhost:3111/health returned empty/no response
- curl to http://localhost:3111/ returned empty/no response
- timeout 10 /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs --help printed "[@agentmemory/mcp] Standalone MCP server v0.9.27 starting..." then was killed by timeout
- No config.yaml or .env found in /Users/davec/MCP_Local/agentmemory/
- .env.example exists but no active .env file
- Directory contains .claude-plugin and .codex-plugin subdirectories, AGENTS.md, CHANGELOG.md

## Concepts
- MCP server
- agentmemory
- standalone.mjs
- REST API health check

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/MCP_Local/agentmemory/.env.example`
- `/Users/davec/MCP_Local/agentmemory/AGENTS.md`

_Importance: 5 · Confidence: 1_
