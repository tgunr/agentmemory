---
type: FileRead
title: Read Hermes config.yaml lines 440-499
description: /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mxvxa7py_67fdd5b14072
tags: ["YAML configuration", "MCP servers", "Hermes config", "fileread"]
timestamp: 2026-12-20T14:09:42.546428+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 2
confidence: 1
---
# Summary

Read the middle section of the Hermes configuration file covering logging, LSP, chat platform integrations, and MCP server definitions. The config shows several MCP servers configured with varying enabled states and authentication methods. File is large (1245 lines) and read was truncated at line 499.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Read lines 440-499 of 1245 total lines (truncated, offset 500 needed)
- Logging: backup_count 3, level INFO, max_size_mb 5
- LSP: enabled true, install_strategy auto, wait_mode document, wait_timeout 5
- Matrix and Mattermost both have require_mention: true
- mcp_discovery_timeout: 60
- MCP servers listed: agentmemory (enabled), apple-mcp, basic-memory (disabled), browser-tools (disabled), canva (disabled, oauth), cloudflare (disabled, oauth)
- AgentMemory MCP uses command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with AGENTMEMORY_URL http://10.1.2.1:3111
- File size: 30982 bytes, not binary, not image

## Concepts
- YAML configuration
- MCP servers
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
