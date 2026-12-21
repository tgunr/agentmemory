---
type: CommandRun
title: Restored Hermes provider api_keys from backups
description: Python script reverted 24 api_key fields across global and profile configs using .bak-20260827-061040 backups
resource: agentmemory://observation/obs_mtbff1as_cbcb2d40b4ff
tags: ["Hermes config", "provider api_key", "YAML backup restore", "ruamel.yaml", "environment variable placeholder", "config profiles", "commandrun"]
timestamp: 2026-08-27T11:15:21.329128+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 7
confidence: 1
---
# Summary

A Python script compared current Hermes YAML configurations against backup files from 2026-08-27 06:10:40 and reverted provider api_key fields that had been replaced with ${...} placeholders. It restored 24 entries across the global config and nine profiles, all to the literal value "not-needed", using ruamel.yaml to preserve formatting and comments. This repairs provider configuration so settings no longer depend on missing environment variable expansions.

## Facts
- Restored original literal api_key values for providers apple-fm, llamacpp, turboquant, and ollama-launch from backup files named *.bak-20260827-061040
- Replaced current values that were environment-variable placeholders (strings starting with ${) with the original literal strings in ~/.hermes/config.yaml and profile configs under ~/.hermes/profiles/*/config.yaml
- Total of 24 api_key entries reverted; every restored value was the literal string "not-needed"
- Files modified with ruamel.yaml preserving quotes and indentation (mapping=2, sequence=4, offset=2); exit code 0
- Reverts affected the global config plus profile directories including ai, cc, default, develop, ollama, personal, ranch, shop, and systems

## Concepts
- Hermes config
- provider api_key
- YAML backup restore
- ruamel.yaml
- environment variable placeholder
- config profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 7 · Confidence: 1_
