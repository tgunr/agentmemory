---
type: CommandRun
title: Inspected Hermes title generation config on pve.local
description: SSH command to grep ~/.hermes/config.yaml for title generation and provider restrictions
resource: agentmemory://observation/obs_mtkatf18_d0b758f59dd1
tags: ["Hermes config", "title generation", "provider auto", "YAML configuration", "commandrun"]
timestamp: 2026-09-02T16:16:30.041688+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Ran an SSH command on pve.local to inspect the Hermes configuration file for title generation settings and any provider restrictions. The title_generation section uses provider: auto with empty model, base_url, and api_key, and a 30-second timeout. No explicit provider allow-lists or NVIDIA/Nemotron restrictions were found, though nemotron-mini:latest appears as an empty config entry at line 808.

## Facts
- Remote host: pve.local
- Config file: ~/.hermes/config.yaml
- title_generation block at lines 203-208: provider: auto, model: '', base_url: '', api_key: '', timeout: 30
- tts_audio_tags at lines 209-211: provider: auto, model: ''
- No allowed-providers, nvidia, or nemotron restrictions found in config
- nemotron-mini:latest: {} appears at line 808
- allowed_channels, allowed_chats, and allowed_rooms are all empty strings at lines 427, 431, 457, 463, 467

## Concepts
- Hermes config
- title generation
- provider auto
- YAML configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
