---
type: CommandRun
title: Restore Hermes config from backup and apply MCP lazy-loading edits
description: Modified 7 config.yaml files across main and 6 profiles
resource: agentmemory://observation/obs_mxmabci3_d7618336a793
tags: ["MCP server lazy loading", "YAML config management", "Hermes platform toolsets", "commandrun"]
timestamp: 2026-12-13T20:16:48.651218+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 6
confidence: 1
---
# Summary

Restored all Hermes configuration files from backups, then cleaned up platform toolsets by removing discord, google_chat, and teams entries and dropping the top-level discord key. Enabled MCP servers that lacked a lazy flag were marked lazy=true across main and six profiles, totaling 87 servers. This reduces startup cost by deferring MCP server initialization.

## Facts
- Restored from backups: /tmp/config.yaml.bak-mcp and /tmp/profiles-{ai,cc,designer,ollama,systems,worker}-config.yaml.bak
- Removed top-level 'discord:' key from config.yaml, cc, ollama, systems profiles
- Removed platform_toolsets.discord, google_chat, teams from all profiles where present
- Set lazy=true on enabled MCP servers lacking it: 8 in main, 2 in ai, 18 in cc, 14 in designer, 14 in ollama, 13 in systems, 18 in worker
- Used ruamel.yaml with preserve_quotes, width 4096, indent mapping=2/sequence=4/offset=2
- Command auto-approved due to saved 'always' approval for overwriting project env/config files

## Concepts
- MCP server lazy loading
- YAML config management
- Hermes platform toolsets

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/designer/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 6 · Confidence: 1_
