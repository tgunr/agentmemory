---
type: CommandRun
title: Search Hermes config for allowed-providers setting
description: SSH to pve.local to inspect ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtkbbbne_512da3ee1660
tags: ["Hermes config", "fallback providers", "allowed providers", "commandrun"]
timestamp: 2026-09-02T16:30:25.461065+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The command inspected the live Hermes config on pve.local. The fallback_providers block is configured with opencode-free/hy3-free. No "allowed-providers" setting exists in the current config; mistral references only appear in a dated backup file, suggesting the setting may have been removed or never present in the active config.

## Facts
- fallback_providers block in ~/.hermes/config.yaml contains one entry: provider opencode-free, model hy3-free
- grep for "allowed-providers|allowed_providers|providers.*permit|permit.*providers|mistra" in ~/.hermes/ found no matches in the live config.yaml
- Only matches were in backup file ~/.hermes/config.yaml.bak.20260614_110834 (mistral references) and provider_models_cache.json
- provider_models_cache.json is a large model cache listing models for openrouter and kilocode providers

## Concepts
- Hermes config
- fallback providers
- allowed providers

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/config.yaml.bak.20260614_110834`
- `~/.hermes/provider_models_cache.json`

_Importance: 4 · Confidence: 1_
