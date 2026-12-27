---
type: CommandRun
title: Extracted Discord config sections from Hermes YAML profiles
description: Ran sed across ~/.hermes profile and root config files to inspect Discord settings
resource: agentmemory://observation/obs_mxma7kio_8624f390e0f3
tags: ["YAML configuration", "Discord bot configuration", "Hermes profiles", "voice_fx", "commandrun"]
timestamp: 2026-12-13T20:13:52.416975+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command inspected multiple Hermes configuration YAML files to compare their Discord sections. All profiles (cc, ollama, systems) plus the root config share identical Discord settings including mention requirements, auto-threading, history backfill, attachment limits, and voice effects configuration with predefined acknowledgment phrases.

## Facts
- Command ran in ~/.hermes extracting lines from profiles/cc/config.yaml (524-545), profiles/ollama/config.yaml (479-500), profiles/systems/config.yaml (527-548), and config.yaml (234-260)
- All four config files contain a Discord section with identical settings: require_mention: true, auto_thread: true, history_backfill: true, history_backfill_limit: 50, reactions: true, allow_any_attachment: false, max_attachment_bytes: 33554432
- Discord voice_fx config: enabled: false, ambient_enabled: true, ambient_gain: 0.18, duck_gain: 0.06, speech_gain: 1, ack_enabled: true
- ack_phrases list includes: "Let me look into that.", "One moment.", "Checking on that now.", "Give me a sec.", "On it."
- Command completed successfully with exit_code 0 and no error

## Concepts
- YAML configuration
- Discord bot configuration
- Hermes profiles
- voice_fx

## Files
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
