---
type: CommandRun
title: Enabled context7 and disabled MCP servers in ai profile
description: Applied Hermes MCP classifier config changes to /Users/davec/.hermes/profiles/ai/config.yaml and verified enabled servers
resource: agentmemory://observation/obs_mtf3onw9_351a0df81dea
tags: ["Hermes MCP configuration", "MCP server enable/disable", "YAML config editing", "context7 MCP server", "MCP reload", "commandrun"]
timestamp: 2026-08-30T00:58:00.054692+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 6
confidence: 1
---
# Summary

The command applied MCP server enable/disable changes to the ai Hermes profile, enabling context7 while disabling many other servers. It then verified the resulting config on disk, showing context7 as the only enabled MCP server. This matters because MCP availability for the profile is now limited to context7 until reload or manual changes.

## Facts
- Ran apply_classify.py with --enable context7 --apply using HERMES_HOME=/Users/davec/.hermes/profiles/ai.
- Planned and wrote changes disabling agentmemory, comfyui, desktop-commander, git, basic-memory, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, ollama-router, and Homebrew.
- Config update reported 23 server flag(s) flipped and wrote /Users/davec/.hermes/profiles/ai/config.yaml.
- Verification showed enabled MCP servers for the ai profile as only ['context7']; canva had enabled key None.
- Suggested reload with hermes mcp reload or toggling MCP off/on in Hermes Desktop settings.

## Concepts
- Hermes MCP configuration
- MCP server enable/disable
- YAML config editing
- context7 MCP server
- MCP reload

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 6 · Confidence: 1_
