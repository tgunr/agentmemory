---
type: CommandRun
title: Hermes config scan script crashes on quick_commands parsing
description: Scanned /Users/davec/.hermes for config.yaml files and per-profile quick_commands/turboquant models
resource: agentmemory://observation/obs_mt9ysf46_1caf5fcd2ffb
tags: ["YAML config parsing", "Hermes profile configuration", "turboquant providers", "commandrun"]
timestamp: 2026-08-26T10:42:06.337589+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A Python script walked /Users/davec/.hermes to inventory config.yaml files and enumerate quick_commands and turboquant models per profile. It successfully listed 13 config files and 10 profiles, but crashed when processing quick_commands because the YAML value was a string rather than a mapping, preventing complete turboquant model enumeration.

## Facts
- Base directory: /Users/davec/.hermes
- 13 config.yaml files found across root, node_modules/comfyui-mcp, profiles, and state-snapshots
- 10 profiles under profiles/: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Profile ollama has a state-snapshots/20260615-094159-pre-update/config.yaml subconfig
- Script crashed with AttributeError: 'str' object has no attribute 'get' at line 35
- Crash occurred because quick_commands YAML value was a string, not a mapping
- turboquant provider/models enumeration was incomplete due to the crash
- exit_code reported as 0 despite the Python traceback

## Concepts
- YAML config parsing
- Hermes profile configuration
- turboquant providers

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
