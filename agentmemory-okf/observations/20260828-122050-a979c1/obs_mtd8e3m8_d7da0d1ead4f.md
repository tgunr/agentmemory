---
type: discovery
title: Locate and inspect Hermes configuration
description: Identifying config file paths and quick_commands definitions
resource: agentmemory://observation/obs_mtd8e3m8_d7da0d1ead4f
tags: ["configuration management", "CLI quick commands", "shell scripting", "Hermes profiles", "discovery"]
timestamp: 2026-08-28T17:34:12.942008+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

The user searched for Hermes configuration files and inspected the 'quick_commands' section of the 'cc' profile. This reveals the available shell and python shortcuts used for productivity and model switching.

## Facts
- Global config exists at ~/.hermes/config.yaml
- Profile-specific config exists at ~/.hermes/profiles/cc/config.yaml
- The 'cc' profile contains various quick_commands including python scripts and bash shell scripts
- Quick commands include scripts for projects.py, am.py, action.py, and tq_switch.sh

## Concepts
- configuration management
- CLI quick commands
- shell scripting
- Hermes profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 4 · Confidence: 1_
