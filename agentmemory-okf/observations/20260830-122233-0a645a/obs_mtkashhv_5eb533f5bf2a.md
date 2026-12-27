---
type: CommandRun
title: Inspected title_generation config on pve.local
description: SSH command read ~/.hermes/config.yaml title_generation block and searched for allowed providers
resource: agentmemory://observation/obs_mtkashhv_5eb533f5bf2a
tags: ["LLM provider configuration", "Hermes config.yaml", "title generation", "Mistral models", "commandrun"]
timestamp: 2026-09-02T16:15:46.575829+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local inspected the title_generation section of ~/.hermes/config.yaml and searched for provider allow-lists. The title_generation provider is set to auto with empty model, base_url, and api_key, while mistral models are configured elsewhere in the file but no explicit openai/nvidia restrictions were found.

## Facts
- title_generation block: provider: auto, model: '', base_url: '', api_key: '', timeout: 30
- mistral entries found at config lines 339, 357, 788, 803, 854 (mistral:latest, mistral-nemo:latest, dolphin-mistral:latest)
- allowed_channels, allowed_chats, allowed_rooms present but empty at lines 427-467
- No openai or nvidia provider restrictions matched in the grep
- Command executed via ssh pve.local with exit code 0

## Concepts
- LLM provider configuration
- Hermes config.yaml
- title generation
- Mistral models

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
