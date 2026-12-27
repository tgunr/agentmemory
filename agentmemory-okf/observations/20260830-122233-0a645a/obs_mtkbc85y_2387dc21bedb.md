---
type: CommandRun
title: Search config for allowed-providers and title_generation context
description: Remote SSH to pve.local, grep ~/.hermes config for provider allowlist and sed lines 150-230 of config.yaml
resource: agentmemory://observation/obs_mtkbc85y_2387dc21bedb
tags: ["Hermes config", "provider allowlist", "models_dev_cache", "title_generation", "commandrun"]
timestamp: 2026-09-02T16:31:07.599374+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

Investigated where provider filtering/allowlisting might be configured. The grep only matched the models_dev_cache.json catalog (provider/model metadata), not config.yaml, and the title_generation section output was truncated. No provider allowlist configuration was found in the hermes config files searched.

## Facts
- Command ran over SSH to pve.local searching ~/.hermes/config.yaml, ~/.hermes/*.yaml, ~/.hermes/*.json for allowed-providers/allowed_providers/provider.*allow/provider_allowlist/restrict
- Only match found was in ~/.hermes/models_dev_cache.json, which is a large cached provider/model catalog (HPC-AI, DeepSeek, Kimi, Claude, GPT entries), not a config allowlist
- No allowed-providers or restrict setting appears in ~/.hermes/config.yaml itself
- title_generation context section (lines 150-230 of config.yaml) was requested but output was truncated by the models_dev_cache.json match

## Concepts
- Hermes config
- provider allowlist
- models_dev_cache
- title_generation

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/models_dev_cache.json`

_Importance: 3 · Confidence: 1_
