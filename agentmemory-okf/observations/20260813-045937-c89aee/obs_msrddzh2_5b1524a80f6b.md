---
type: FileRead
title: Read Hermes configuration
description: Inspecting /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_msrddzh2_5b1524a80f6b
tags: ["MCP server configuration", "environment variables", "YAML configuration", "fileread"]
timestamp: 2026-08-13T10:23:09.767463+00:00
source: agentmemory
session_id: 20260813_045937_c89aee
importance: 3
confidence: 1
---
# Summary

The user read a portion of the Hermes configuration file to identify service settings. This reveals the operational paths and environment variables for the Docmost MCP server.

## Facts
- File contains configuration for Redmine and Docmost MCP servers.
- Docmost MCP is enabled and uses Node.js at /opt/homebrew/bin/node.
- Docmost MCP entry point is /Volumes/AI/Servers/MCP/docmost-mcp/build/index.js.
- Docmost API URL is configured as http://pve.local:4000/api.

## Concepts
- MCP server configuration
- environment variables
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
