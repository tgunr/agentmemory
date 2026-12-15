---
type: FileRead
title: Read cli-dispatch.md documentation
description: Investigating the /route command dispatch mechanism
resource: agentmemory://observation/obs_mt31zozd_ee956135a56a
tags: ["command dispatch", "quick_commands", "configuration-driven routing", "YAML configuration", "fileread"]
timestamp: 2026-08-21T14:37:21.334608+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

The agent read the documentation for the CLI dispatch system to understand how the /route command is handled. This reveals that command routing is configuration-driven via quick_commands rather than hardcoded in the CLI logic.

## Facts
- /route <prompt> is dispatched via quick_commands in config.yaml
- It does not use a cli.py::process_command branch
- The dispatch path begins with definitions in config.yaml

## Concepts
- command dispatch
- quick_commands
- configuration-driven routing
- YAML configuration

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md`

_Importance: 5 · Confidence: 1_
