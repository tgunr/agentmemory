---
type: file_edit
title: Bulk edit Hermes config.yaml files: drop unused adapters, enable lazy MCP
description: Modified main config + 6 profiles (ai, cc, designer, ollama, systems, worker)
resource: agentmemory://observation/obs_mxmaa5lu_50021973c1ef
tags: ["Hermes config", "MCP lazy registration", "platform_toolsets cleanup", "YAML editing with ruamel", "file_edit"]
timestamp: 2026-12-13T20:15:53.058798+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 6
confidence: 1
---
# Summary

Applied a consistent cleanup across the main Hermes config and all six profile configs. Removed activation evidence for unused chat adapters (Discord/Google Chat/Teams) and enabled lazy registration from the schema cache for every enabled MCP server that did not already specify lazy. Backups were saved to /tmp before modification.

## Facts
- Backed up all 7 config.yaml files to /tmp before editing
- Dropped top-level `discord:` placeholder block from config.yaml, cc, ollama, systems
- Removed `discord`, `google_chat`, `teams` from `platform_toolsets` in config.yaml, cc, designer, ollama, systems
- Set `lazy=true` on enabled MCP servers lacking the key: config.yaml 8, ai 2, cc 18, designer 14, ollama 14, systems 13, worker 18
- Preserved YAML formatting/quotes via ruamel.yaml with width 4096
- Files: /Users/davec/.hermes/config.yaml and /Users/davec/.hermes/profiles/{ai,cc,designer,ollama,systems,worker}/config.yaml

## Concepts
- Hermes config
- MCP lazy registration
- platform_toolsets cleanup
- YAML editing with ruamel

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/designer/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 6 · Confidence: 1_
