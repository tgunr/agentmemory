---
type: CommandRun
title: Inspect Hermes default classify quick_command
description: queried ~/.hermes profiles/default/config.yaml via Python YAML loader
resource: agentmemory://observation/obs_mtf7iebc_69d90d8f8566
tags: ["Hermes profile configuration", "quick_commands YAML mapping", "autonomous-ai-agents classify script", "commandrun"]
timestamp: 2026-08-30T02:45:06.164559+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

Ran a Python snippet under ~/.hermes to load the default profile's YAML config and print the classify quick_command definition. The command executes a classify script at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py with "$1" as the argument, typed as exec. This confirms how the default profile maps the classify command to its implementation script.

## Facts
- Available profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- default profile classify command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"
- Command type is exec
- Configs are YAML at ~/.hermes/profiles/{profile}/config.yaml with a quick_commands section
- Exit code was 0 with no error

## Concepts
- Hermes profile configuration
- quick_commands YAML mapping
- autonomous-ai-agents classify script

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 3 · Confidence: 1_
