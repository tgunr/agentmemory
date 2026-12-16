---
type: CommandRun
title: Inspect Hermes and MCP configurations
description: Checking local LLM providers and MCP server directory
resource: agentmemory://observation/obs_mudglm5f_4eee9c9aaf7e
tags: ["MCP (Model Context Protocol)", "LLM provider configuration", "local inference", "hermes config", "commandrun"]
timestamp: 2026-09-23T02:03:42.814320+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 5
confidence: 1
---
# Summary

The user inspected the ~/.hermes/config.yaml to identify active LLM providers and checked the ~/.mcp/ directory to understand available Model Context Protocol servers. This reveals the presence of a memory server and Apple-specific integration configurations.

## Facts
- Hermes config defines 'apple-fm' provider at http://localhost:8001/v1
- 'llamacpp' provider is running at http://127.0.0.1:8081/v1
- MCP directory (~/.mcp/) contains 'memory_server', 'servers', and 'setup_memory_server.sh'
- Skills hub includes 'apple-reminders', 'arxiv', and others

## Concepts
- MCP (Model Context Protocol)
- LLM provider configuration
- local inference
- hermes config

## Files
- `~/.hermes/config.yaml`
- `~/.mcp/memory_server`
- `~/.mcp/setup_memory_server.sh`
- `~/.mcp/memory_server_config.json`

_Importance: 5 · Confidence: 1_
