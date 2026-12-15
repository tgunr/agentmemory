---
type: FileRead
title: Read AI Configuration Profile
description: Inspecting MCP server configurations in config.yaml
resource: agentmemory://observation/obs_mucxb4dn_21f79be91cc8
tags: ["MCP server", "Model Context Protocol", "YAML configuration", "fileread"]
timestamp: 2026-09-22T17:03:40.521468+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

The user read the AI configuration profile to identify available and active MCP servers. This provides context on which tools (like context7) are currently integrated into the agent's environment.

## Facts
- The config file contains various Model Context Protocol (MCP) server definitions.
- Currently enabled MCP server: context7 (using @upstash/context7-mcp).
- Many other servers are defined but disabled, including brave-search, puppeteer, and atlassian.
- The configuration includes environment variables for several tools like Redmine, Docmost, and Zen.

## Concepts
- MCP server
- Model Context Protocol
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
