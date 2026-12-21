---
type: FileRead
title: Read AI profile MCP server configuration
description: Inspected lines 355-379 of the AI profile config.yaml, covering Atlassian, Redmine, and Docmost MCP entries.
resource: agentmemory://observation/obs_mu9jh235_7ca723a7b0f4
tags: ["MCP server configuration", "mcp-atlassian", "Redmine MCP", "Docmost", "YAML config", "fileread"]
timestamp: 2026-09-20T08:13:04.335509+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 2
confidence: 1
---
# Summary

The read exposed MCP server configuration in the AI profile, showing several integrations are disabled. Atlassian and Redmine entries contain connection URLs and credential environment variables, while the Docmost entry starts with a Node.js executable path. This matters because enabled MCP servers and their credentials determine available tool integrations.

## Facts
- File is /Users/davec/.hermes/profiles/ai/config.yaml, 13,742 bytes, 481 total lines; this read returned lines 355-379 and was truncated.
- An Atlassian MCP entry uses mcp-atlassian==0.11.12 and is disabled; it sets CONFLUENCE_URL to https://polymicro.atlassian.net/wiki and JIRA_URL to https://polymicro.atlassian.net, with username davec@polymicro.net for both.
- CONFLUENCE_API_TOKEN and JIRA_API_TOKEN entries are present, but their values are secrets and were omitted from this summary.
- A Redmine MCP entry uses npx with args -y and @onozaty/redmine-mcp-server, is disabled, and sets REDMINE_URL to http://pve.local:3000; another Redmine environment value appears redacted.
- The visible Docmost entry begins with command /opt/homebrew/bin/node, with its arguments not included in this read.

## Concepts
- MCP server configuration
- mcp-atlassian
- Redmine MCP
- Docmost
- YAML config

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 2 · Confidence: 1_
