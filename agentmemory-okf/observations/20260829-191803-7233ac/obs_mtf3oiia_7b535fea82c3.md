---
type: CommandRun
title: Inspect ai profile MCP servers and dry-run context7-only apply
description: Checked /Users/davec/.hermes/profiles/ai/config.yaml and previewed apply_classify.py --enable context7
resource: agentmemory://observation/obs_mtf3oiia_7b535fea82c3
tags: ["MCP servers", "Hermes profiles", "config.yaml enable/disable", "dry-run apply script", "context7", "commandrun"]
timestamp: 2026-08-30T00:57:53.070531+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The agent inspected the ai profile's MCP server configuration to confirm the full set of enabled servers and the status of canva. A dry run of the context7-only classifier showed it would disable 18 other servers, but no config file was written because --apply was omitted. This matters before actually applying the profile change.

## Facts
- ai profile enabled servers: agentmemory, comfyui, desktop-commander, git, basic-memory, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, ollama-router, Homebrew (19).
- ai profile disabled servers: cloudflare, hugging_face, paypal, stripe, canva.
- canva exists in mcp_servers but has no enabled key (enabled resolves None), and desktop-commander is enabled=True.
- Dry run of HERMES_HOME=/Users/davec/.hermes/profiles/ai apply_classify.py --enable context7 would disable 18 servers: agentmemory, comfyui, desktop-commander, git, basic-memory, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, ollama-router, Homebrew.
- Dry run made no changes; re-running with --apply is required to write config.yaml. context7 remains enabled and is not in the disable list.
- Script path used: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py; command exited 0 with no error.

## Concepts
- MCP servers
- Hermes profiles
- config.yaml enable/disable
- dry-run apply script
- context7

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
