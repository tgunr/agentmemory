---
type: discovery
title: hermes-browser-use-key skill content retrieved
description: Skill view output for wiring Browser Use cloud browser in Hermes
resource: agentmemory://observation/obs_mue16sq7_fb5e509a47fd
tags: ["Browser Use cloud browser", "Hermes plugin configuration", ".env secrets management", "Apple Notes API key retrieval", "discovery"]
timestamp: 2026-09-23T11:40:03.437731+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full documentation for hermes-browser-use-key, explaining how to enable the bundled browser-browser-use plugin, retrieve the BROWSER_USE_API_KEY from Apple Notes via the apple-mcp MCP server, and safely append it to ~/.hermes/.env without hand-editing config.yaml. It also documents a terminal tool-routing bug workaround and the requirement to restart Hermes for env changes to load.

## Facts
- Skill name: hermes-browser-use-key, version 1.0.0, author davec, license MIT
- Tags: browser, plugin, config, env, apple-notes, keys
- Related skills: configuration/hermes-ssh-terminal, apple/apple-notes
- Plugin path: ~/.hermes/hermes-agent/plugins/browser/browser_use/ (bundled, cloud-only)
- Requires BROWSER_USE_API_KEY stored in ~/.hermes/.env, never hand-edited into config.yaml
- .env changes require Hermes restart (hermes restart) to take effect
- Free tier: 3 concurrent browsers, 10 agent tasks/month; PAYG from ~$0.02/hr
- hermes plugins doctor returns spurious error for bundled plugins; hermes plugins list is the truth
- Key retrieval via mcp__apple_mcp__notes searchText="BROWSER_USE_API_KEY", parse bu_... token
- Safe .env append is idempotent using grep -qxF check, with timestamped backup first

## Concepts
- Browser Use cloud browser
- Hermes plugin configuration
- .env secrets management
- Apple Notes API key retrieval

## Files
- `~/.hermes/hermes-agent/plugins/browser/browser_use/`
- `~/.hermes/config.yaml`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
