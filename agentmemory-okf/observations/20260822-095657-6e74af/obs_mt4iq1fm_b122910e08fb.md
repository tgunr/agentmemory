---
type: CommandRun
title: Inspect quick_commands across Hermes profiles
description: Looped over 9 profiles dumping config.yaml quick_commands blocks
resource: agentmemory://observation/obs_mt4iq1fm_b122910e08fb
tags: ["Hermes profiles", "quick_commands", "config.yaml", "commandrun"]
timestamp: 2026-08-22T15:13:30.559424+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Ran a shell loop to dump the quick_commands section from each Hermes profile config.yaml. Common commands (route/classify/optimize) are consistent across profiles, while profile-specific commands differ (session transfer/merge, project management, llamacpp swap). Output was truncated mid-develop, so later profiles' details are incomplete.

## Facts
- Profiles inspected: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All profiles share route, classify, optimize quick_commands pointing at model-selection-routing/classify scripts
- ai profile extra commands: session-transfer, llamacpp-swap; has _config_version 33, plugins enabled agentmemory_observer, platform_toolsets cli browser
- cc profile extra commands: session-merge, session-move, project-list/stats/detect, session-transfer; hooks_auto_accept false
- default profile extra command: session-transfer; has skills section
- Output truncated after develop profile (full details for ollama/personal/ranch/shop/systems not captured)

## Concepts
- Hermes profiles
- quick_commands
- config.yaml

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`

_Importance: 3 · Confidence: 1_
