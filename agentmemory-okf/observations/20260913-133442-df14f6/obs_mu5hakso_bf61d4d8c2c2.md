---
type: FileRead
title: Hermes MCP server configuration read
description: /Users/davec/.hermes/config.yaml lines 918-1051
resource: agentmemory://observation/obs_mu5hakso_bf61d4d8c2c2
tags: ["MCP server configuration", "Model Context Protocol", "YAML config", "environment variable substitution", "fileread"]
timestamp: 2026-09-17T12:00:58.051338+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

The agent read a section of the Hermes config.yaml file defining configured Model Context Protocol servers. The configuration lists commands, arguments, environment variable substitutions, enabled states, and tool exclusions for servers including agentmemory, desktop-commander, git, brave-search, apple-mcp, iMCP, and others, most of which are currently disabled.

## Facts
- agentmemory MCP server enabled at /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with AGENTMEMORY_URL=http://localhost:3111
- desktop-commander MCP via npx @wonderwhy-er/desktop-commander excludes 13 file and search tools
- git MCP configured via uvx with mcp==1.2.0 and mcp-server-git==0.5.0
- apple-mcp and iMCP are enabled; iMCP runs from /Applications/iMCP.app/Contents/MacOS/imcp-server
- Disabled servers include comfyui, basic-memory, context7, browser-tools, sequential-thinking, puppeteer, atlassian, redmine, docmost, and zen
- atlassian section references Confluence/JIRA at polymicro.atlassian.net for user davec@polymicro.net
- zen server references GEMINI_API_KEY, OPENAI_API_KEY, XAI_API_KEY, and OPENROUTER_API_KEY environment variables

## Concepts
- MCP server configuration
- Model Context Protocol
- YAML config
- environment variable substitution

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
