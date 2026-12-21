---
type: Observation
title: Viewed hermes-browser-use-key skill documentation
description: post_tool_call hook for skill_view of hermes-browser-use-key
resource: agentmemory://observation/obs_mudtkq7o_8eb7e1c8081f
tags: ["Hermes plugins", "Browser Use API key", "Apple Notes", ".env configuration", "terminal routing bug", "observation"]
timestamp: 2026-09-23T08:06:56.433362+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

The agent viewed the hermes-browser-use-key skill, which documents how to wire the Browser Use cloud browser plugin into Hermes by retrieving a BROWSER_USE_API_KEY from Apple Notes and safely writing it to ~/.hermes/.env. It covers plugin enablement, key extraction via apple-mcp, idempotent .env appending with backup, and warnings about the terminal tool-routing bug and spurious hermes plugins doctor errors for bundled plugins.

## Facts
- Skill name: hermes-browser-use-key, version 1.0.0, author: davec, license: MIT
- Description: Wire Browser Use cloud browser in Hermes from Notes
- Browser Use plugin is bundled at ~/.hermes/hermes-agent/plugins/browser/browser_use/ and is cloud-only, requiring BROWSER_USE_API_KEY
- Free tier: 3 concurrent browsers, 10 agent tasks/month; PAYG from ~$0.02/hr
- BROWSER_USE_API_KEY must be stored in ~/.hermes/.env, never hand-edited in ~/.hermes/config.yaml
- .env changes require hermes restart to take effect (read at process start)
- Key retrieved from Apple Notes via mcp__apple_mcp__notes with operation=search and searchText="BROWSER_USE_API_KEY"
- hermes plugins doctor returns spurious error for bundled plugins; hermes plugins list is the truth
- Browser Use reads key via get_secret("BROWSER_USE_API_KEY") env lookup
- Contrast: vercel-labs/agent-browser (Kernel) is separate, local/key-free mode available, different from browser-use

## Concepts
- Hermes plugins
- Browser Use API key
- Apple Notes
- .env configuration
- terminal routing bug

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/hermes-agent/plugins/browser/browser_use/`

_Importance: 5 · Confidence: 1_
