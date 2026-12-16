---
type: CommandRun
title: Enumerate Hermes profile configurations
description: Scanning ~/.hermes/profiles for workspace directory settings
resource: agentmemory://observation/obs_mthim4ru_e68c9fbb5830
tags: ["Hermes profiles", "workspace directory configuration", "config.yaml", "commandrun"]
timestamp: 2026-08-31T17:31:28.550577+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

The command attempted to discover workspace directory configurations across multiple Hermes profiles. While the profiles were successfully identified, the specific directory keys returned no matching data, suggesting they might be unset or use different naming conventions.

## Facts
- Profiles identified: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Attempted to grep working_dir, workspace_dir, cwd, and default_workspace in config.yaml files
- No directory configuration values were returned in the output for the scanned profiles

## Concepts
- Hermes profiles
- workspace directory configuration
- config.yaml

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 3 · Confidence: 1_
