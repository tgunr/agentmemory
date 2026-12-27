---
type: CommandRun
title: Gateway processes, launchd env, and per-profile MCP server status
description: Diagnostic shell command output for Hermes gateway inspection
resource: agentmemory://observation/obs_mtf3ggw0_17c31dd8b049
tags: ["Hermes gateway", "launchd LaunchAgent", "MCP servers", "profile config.yaml", "commandrun"]
timestamp: 2026-08-30T00:51:37.723656+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to inspect running Hermes gateway processes, their launchd environment (HERMES_HOME, venv PATH), and enabled MCP servers across four profile configs. Found two active gateway PIDs, one loaded launchd agent with HERMES_HOME set, and varying MCP server counts per profile (default 12, ai 19, cc 17, develop 3). This establishes which gateway instance is active and what MCP capabilities each profile exposes.

## Facts
- Two gateway processes running: PID 70282 (wrapped with stderr_timestamp + error log) and PID 70316, both executing hermes_cli.main gateway run --replace --external-supervisor
- Launchd agent ai.hermes.gateway is loaded (gui/501) with HERMES_HOME=/Users/davec/.hermes, working directory /Users/davec/.hermes, venv at /Users/davec/.hermes/hermes-agent/.venv
- Launchd agent ai.hermes.gateway-ollama is not loaded
- Profile default: 12 enabled MCP servers including agentmemory, cloudflare, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, Homebrew
- Profile ai: 19 enabled MCP servers including comfyui, desktop-commander, git, puppeteer, atlassian, zen, ollama-router
- Profile cc: 17 enabled MCP servers
- Profile develop: 3 enabled MCP servers: agentmemory, redmine, Homebrew

## Concepts
- Hermes gateway
- launchd LaunchAgent
- MCP servers
- profile config.yaml

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
