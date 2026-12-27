---
type: CommandRun
title: Searched Hermes configs for Discord enabled sections
description: Ran terminal grep across ~/.hermes config files
resource: agentmemory://observation/obs_mxma6vk6_74ce376f795a
tags: ["configuration file search", "grep pattern matching", "hermes config", "Discord integration", "commandrun"]
timestamp: 2026-12-13T20:13:20.070006+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to search all Hermes configuration files for Discord integration sections marked as enabled. The search returned only file headers with no matching content, indicating no Discord-enabled configurations currently exist across the base config and all seven profile configs.

## Facts
- Command searched config.yaml and profiles/*/config.yaml for "enabled: true" combined with "discord"
- No matching Discord-enabled sections found in any config file
- Profiles checked: ai, cc, default, designer, ollama, systems, worker
- Exit code 0, duration 114ms, no errors

## Concepts
- configuration file search
- grep pattern matching
- hermes config
- Discord integration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 3 · Confidence: 1_
