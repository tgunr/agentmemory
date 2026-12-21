---
type: Search
title: MCP configuration discovered in Hermes config.yaml
description: grep for "mcp" in /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mu5haf11_7e6e393623ce
tags: ["MCP (Model Context Protocol)", "MCP servers", "protocolo MCP", "Hermes configuration", "search"]
timestamp: 2026-09-17T12:00:50.578191+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 5
confidence: 1
---
# Summary

A terminal grep search of the Hermes configuration file revealed extensive Model Context Protocol (MCP) integration settings, including discovery timeouts, toolset inheritance, local and remote MCP server definitions, and dependency packages. This surfaces the full MCP footprint used by the agent environment.

## Facts
- Searched /Users/davec/.hermes/config.yaml for MCP references; 80+ lines matched
- Line 209: mcp_discovery_timeout: 60; Line 639: mcp_reload_confirm: true
- Line 276: mcp section; Line 481: inherit_mcp_toolsets: true
- Toolsets include mcp-router-guide (line 559) and touchdesigner-mcp (line 575)
- mcp_servers section begins at line 918 with multiple server definitions
- Configured servers include standalone.mjs, comfyui-mcp, apple-mcp, browser-tools-mcp, iMCP, zen-mcp-server, mcp-ollama-router
- Remote MCP URLs: cloudflare, huggingface, paypal, stripe, canva
- Installed packages: mcp==1.2.0, mcp-server-git==0.5.0, mcp-atlassian==0.11.12, @upstash/context7-mcp, @dhravya/apple-mcp, @onozaty/redmine-mcp-server

## Concepts
- MCP (Model Context Protocol)
- MCP servers
- protocolo MCP
- Hermes configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
