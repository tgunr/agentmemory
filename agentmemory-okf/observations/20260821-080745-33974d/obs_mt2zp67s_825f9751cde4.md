---
type: CommandRun
title: Restore Hermes config.yaml from git and verify state
description: Ran git checkout on ~/.hermes/config.yaml, then validated MCP servers and config check
resource: agentmemory://observation/obs_mt2zp67s_825f9751cde4
tags: ["git checkout", "YAML configuration", "MCP servers", "configuration validation", "Hermes", "commandrun"]
timestamp: 2026-08-21T13:33:11.221379+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

Restored the Hermes configuration file from git to preserve formatting and correct state, then verified it parses as valid YAML with 20 enabled and 2 disabled MCP servers. The `hermes config check` command confirmed all required API keys and tokens are present, and the file contains 1129 lines. The operation completed successfully with exit code 0.

## Facts
- Restored /Users/davec/.hermes/config.yaml via `git checkout -- config.yaml`
- 20 MCP servers enabled: agentmemory, comfyui, desktop-commander, git, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, cloudflare, hugging_face, paypal, stripe
- 2 MCP servers disabled: basic-memory, ollama-router
- `hermes config check` passed for 10 credentials: OPENROUTER_API_KEY, GEMINI_API_KEY, XAI_API_KEY, BRAVE_SEARCH_API_KEY, FAL_KEY, TELEGRAM_BOT_TOKEN, TELEGRAM_ALLOWED_USERS, BLUEBUBBLES_SERVER_URL, BLUEBUBBLES_PASSWORD, BLUEBUBBLES_ALLOWED_USERS
- config.yaml is 1129 lines; command exited with code 0

## Concepts
- git checkout
- YAML configuration
- MCP servers
- configuration validation
- Hermes

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
