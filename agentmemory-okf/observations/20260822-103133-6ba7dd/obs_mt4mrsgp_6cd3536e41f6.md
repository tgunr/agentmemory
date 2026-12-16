---
type: CommandRun
title: Inspect Hermes environment and MCP server configuration
description: Checking environment variables and active MCP server profiles
resource: agentmemory://observation/obs_mt4mrsgp_6cd3536e41f6
tags: ["MCP (Model Context Protocol)", "environment variables", "YAML configuration", "Hermes profile", "commandrun"]
timestamp: 2026-08-22T17:06:50.710157+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 5
confidence: 1
---
# Summary

The command inspected the Hermes environment variables and parsed the development profile's YAML configuration. This revealed the file system location for configurations and the list of available Model Context Protocol (MCP) servers currently registered in the develop profile.

## Facts
- HERMES_HOME is set to /Users/davec/.hermes/profiles/develop
- Hermes config path is /Users/davec/.hermes/profiles/develop/config.yaml
- Active MCP servers include: BetterTouchTool, agentmemory, apple-mcp, atlassian, basic-memory, brave-search, browser-tools, context7, desktop-commander, docmost, git, iMCP, macos-community, ollama-router, puppeteer, redmine, sequential-thinking, zen

## Concepts
- MCP (Model Context Protocol)
- environment variables
- YAML configuration
- Hermes profile

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
