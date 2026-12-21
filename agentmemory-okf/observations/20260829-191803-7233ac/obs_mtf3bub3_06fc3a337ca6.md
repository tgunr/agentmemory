---
type: CommandRun
title: Checked active HERMES_HOME config and enabled MCP servers
description: Inspected /Users/davec/.hermes/config.yaml before applying a classification script
resource: agentmemory://observation/obs_mtf3bub3_06fc3a337ca6
tags: ["HERMES_HOME", "config.yaml", "MCP servers", "enabled/disabled server state", "commandrun"]
timestamp: 2026-08-30T00:48:01.835328+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 2
confidence: 1
---
# Summary

The terminal check determined which HERMES_HOME config applies and summarized which MCP servers are currently enabled or disabled. This is relevant context for any configuration modification or classification script targeting that profile.

## Facts
- HERMES_HOME was unset, so the default ~/.hermes would be used.
- The target config path was /Users/davec/.hermes/config.yaml.
- 11 MCP servers were enabled: agentmemory, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, and Homebrew.
- 13 MCP servers were disabled: comfyui, desktop-commander, git, basic-memory, puppeteer, atlassian, zen, ollama-router, cloudflare, hugging_face, paypal, stripe, and canva.
- The command exited with code 0 and no error.

## Concepts
- HERMES_HOME
- config.yaml
- MCP servers
- enabled/disabled server state

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
