---
type: file_edit
title: config.yaml quick_commands "am" reformatted and version bumped
description: ~/.hermes/config.yaml diff
resource: agentmemory://observation/obs_mt4j3mig_dfc028e06884
tags: ["config migration", "quick_commands", "YAML normalization", "file_edit"]
timestamp: 2026-08-22T15:24:04.406141+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A git diff of ~/.hermes/config.yaml revealed the "am" quick command entry being normalized into a structured mapping form (command/args_hint/description/type) instead of a quoted scalar, alongside a config version bump from 33 to 38. This likely reflects a config migration/normalization step.

## Facts
- The "am" quick_command was reformatted from a single quoted string into a structured multi-line mapping with command, args_hint, description, and type fields
- args_hint set to "<search|status|remember|recall|grep> [...]"
- description set to "Search/query the local AgentMemory instance"
- _config_version bumped from 33 to 38
- Context lines show surrounding quick_commands entries including "action" and "classify"

## Concepts
- config migration
- quick_commands
- YAML normalization

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
