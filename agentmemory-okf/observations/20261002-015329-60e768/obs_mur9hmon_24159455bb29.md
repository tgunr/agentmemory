---
type: discovery
title: Inspected Hermes config quick_commands and python3 usage
description: Terminal grep of ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mur9hmon_24159455bb29
tags: ["Hermes config.yaml quick_commands", "python3 script execution", "HERMES_HOME environment variable", "discovery"]
timestamp: 2026-10-02T17:53:26.037065+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the live Hermes root config to find quick_commands definitions and any bare python3 invocations. The output confirms HERMES_HOME is set, quick_commands exists at line 881 with action and am subcommands, and numerous python3 command references span lines 467 through 960 across multiple skill directories. This establishes the current state of command execution configuration in Hermes.

## Facts
- HERMES_HOME=/Users/davec/.hermes
- Config file path: /Users/davec/.hermes/config.yaml
- quick_commands section starts at line 881
- quick_commands includes action (python3 ~/.hermes/scripts/action.py "$1") and am (python3 ~/.hermes/scripts/am.py "$@")
- 19 bare python3 command references found across lines 467-960
- python3 commands reference scripts in ~/.hermes, ~/sources/hermes-knowledge, and ~/sources/hermes-knowledge/skills paths

## Concepts
- Hermes config.yaml quick_commands
- python3 script execution
- HERMES_HOME environment variable

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
