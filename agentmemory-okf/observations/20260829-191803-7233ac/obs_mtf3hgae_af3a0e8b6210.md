---
type: CommandRun
title: Checked develop profile mcp_servers configuration
description: Verified context7 MCP server is disabled in HERMES_HOME develop profile
resource: agentmemory://observation/obs_mtf3hgae_af3a0e8b6210
tags: ["mcp_servers", "Hermes profile configuration", "context7 MCP server", "commandrun"]
timestamp: 2026-08-30T00:52:23.601516+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the develop profile under HERMES_HOME and read its config.yaml to determine MCP server state. The output confirms context7 is currently disabled while agentmemory, redmine, and Homebrew are enabled. This matters because enabling context7 would require flipping its enabled flag in this config file.

## Facts
- Directory /Users/davec/.hermes/profiles/develop/ exists with 89MB of contents including config.yaml
- config.yaml top-level keys include 'mcp_servers' among 70+ configuration sections
- mcp_servers is a dict containing enabled servers: ['agentmemory', 'redmine', 'Homebrew']
- 22 mcp_servers are disabled
- context7 mcp_server has enabled: False
- Command exit code was 0 with no errors

## Concepts
- mcp_servers
- Hermes profile configuration
- context7 MCP server

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
