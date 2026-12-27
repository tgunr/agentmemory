---
type: CommandRun
title: Inspected Hermes config for am/action keys
description: Checked ~/.hermes/config.yaml and nine profile configs for am or action entries
resource: agentmemory://observation/obs_mt4izj44_00e5708ccaa5
tags: ["YAML configuration inspection", "Hermes profile configuration", "grep pattern matching", "commandrun"]
timestamp: 2026-08-22T15:20:53.376185+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 2
confidence: 1
---
# Summary

A diagnostic terminal command searched the Hermes configuration and profile files for "am" or "action" entries. The only default-config hits were substring matches inside "telegram:" settings, not an explicit am entry, and none of the checked profiles defined those keys. This indicates the desired settings are not present in the inspected configuration, with exit code 1 reflecting no final grep matches.

## Facts
- The command grepped ~/.hermes/config.yaml for "am:" with 3 lines of context and looped over profiles default, ai, cc, develop, ollama, personal, ranch, shop, and systems.
- In the default config, the "am:" pattern matched line 414 "telegram:" with context showing streaming: true and discord streaming: false; it also matched line 624 "telegram:" with context showing reactions: false, allowed_chats: '', and extra.
- No profile config contained lines matching leading "am:" or "action:"; all nine profile checks produced no output.
- The terminal command returned exit code 1.

## Concepts
- YAML configuration inspection
- Hermes profile configuration
- grep pattern matching

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 2 · Confidence: 1_
