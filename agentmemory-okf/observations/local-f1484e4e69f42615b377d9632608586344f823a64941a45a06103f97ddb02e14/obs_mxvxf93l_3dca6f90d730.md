---
type: CommandRun
title: Inspected Hermes memory config and agentmemory plugin
description: Ran sed/grep/ls on ~/.hermes/profiles/develop to verify memory settings and plugin installation
resource: agentmemory://observation/obs_mxvxf93l_3dca6f90d730
tags: ["Hermes memory provider configuration", "agentmemory plugin", "YAML config inspection", "commandrun"]
timestamp: 2026-12-20T14:13:37.615681+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed shell commands via hermes_tools.terminal to read memory configuration sections of develop config.yaml and inspect the agentmemory plugin directory. Output confirms agentmemory is the active memory provider with specific limits and that the plugin is installed and enabled. This matters for understanding the current memory subsystem setup.

## Facts
- Memory provider is agentmemory; memory_enabled: true, flush_min_turns: 6, memory_char_limit: 4096, user_char_limit: 1375, write_approval: false, user_profile_enabled: true
- MOA is enabled with aggregator model anthropic/claude-opus-4.8 via provider openrouter
- agentmemory plugin is listed under enabled plugins at ~/.hermes/profiles/develop/plugins/agentmemory/
- plugin.yaml declares name: agentmemory and homepage: https://github.com/rohitg00/agentmemory

## Concepts
- Hermes memory provider configuration
- agentmemory plugin
- YAML config inspection

## Files
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/develop/plugins/agentmemory/plugin.yaml`

_Importance: 5 · Confidence: 1_
