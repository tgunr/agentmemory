---
type: CommandRun
title: Inspect Hermes Configuration and MCP Servers
description: Audit of enabled/disabled MCP servers and configuration settings
resource: agentmemory://observation/obs_muqkwf0l_38492efac41a
tags: ["MCP servers", "Model Context Protocol", "Configuration audit", "environment variables", "commandrun"]
timestamp: 2026-10-02T06:25:05.538590+00:00
source: agentmemory
session_id: 20261002_012002_5c93fd
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic script to parse the Hermes configuration file. This provided a status report on all Model Context Protocol (MCP) servers and confirmed the active LLM model settings and session dump availability.

## Facts
- Total MCP servers: 17 (6 enabled, 11 disabled)
- Enabled servers: agentmemory, apple-mcp, browser-tools, docmost, iMCP, redmine
- Model configuration: provider 'kilocode' using 'kilo-auto/efficient' via https://api.kilo.ai/api/gateway
- HERMES_DUMP_REQUESTS environment variable is set
- Session dump files span from 2026-06-10 to 2026-10-02

## Concepts
- MCP servers
- Model Context Protocol
- Configuration audit
- environment variables

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
