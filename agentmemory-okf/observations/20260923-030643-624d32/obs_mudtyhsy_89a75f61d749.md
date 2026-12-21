---
type: FileRead
title: hermes-browser-use-key skill viewed
description: Browser Use cloud browser key setup for Hermes from Apple Notes
resource: agentmemory://observation/obs_mudtyhsy_89a75f61d749
tags: ["Browser Use cloud browser", "Hermes plugin configuration", "Apple Notes secret retrieval", ".env file management", "environment variable injection", "fileread"]
timestamp: 2026-09-23T08:17:38.719151+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-browser-use-key skill documentation, which describes wiring the Browser Use cloud browser plugin in Hermes using a BROWSER_USE_API_KEY stored in Apple Notes. The skill covers enabling the bundled plugin, extracting the key via the apple-mcp server, safely appending it to ~/.hermes/.env (idempotent, with backup), and restarting Hermes so the key takes effect. It also details safety rules (never edit config.yaml directly), masks the key in output, and warns against confusing Browser Use with vercel-labs/agent-browser (Kernel).

## Facts
- Skill: hermes-browser-use-key v1.0.0, author davec, MIT license; tags: browser, plugin, config, env, apple-notes, keys
- Related skills: configuration/hermes-ssh-terminal, apple/apple-notes
- Bundled plugin: ~/.hermes/hermes-agent/plugins/browser/browser_use/ (cloud-only, no local mode)
- Required env var: BROWSER_USE_API_KEY, stored in ~/.hermes/.env — never hand-edit ~/.hermes/config.yaml
- .env changes require Hermes restart (hermes restart); running process won't pick up new key
- Key retrieved from Apple Notes via mcp__apple_mcp__notes search (read-only), not the osascript write path
- Browser Use is distinct from vercel-labs/agent-browser (Kernel); do not conflate the two
- Free tier: 3 concurrent browsers, 10 agent tasks/month; PAYG from ~$0.02/hr
- Known issues: hermes plugins doctor returns spurious path error for bundled plugin; terminal vs read_terminal tool-routing bug can block in-session shell edits

## Concepts
- Browser Use cloud browser
- Hermes plugin configuration
- Apple Notes secret retrieval
- .env file management
- environment variable injection

## Files
- `~/.hermes/hermes-agent/plugins/browser/browser_use/`
- `~/.hermes/config.yaml`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
