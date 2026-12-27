---
type: CommandRun
title: Inspected Hermes kanban/dispatcher config and plugin
description: Terminal read-only check in ~/.hermes after a post_tool_call hook
resource: agentmemory://observation/obs_muqmiz1z_2aaeca0469f3
tags: ["Hermes agent configuration", "kanban plugin", "dispatcher configuration", "YAML config inspection", "project registry", "commandrun"]
timestamp: 2026-10-02T07:10:37.557562+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

A terminal inspection of the Hermes home configuration found a possibly empty kanban section, no dispatcher key, an empty project list, and an existing kanban plugin directory. This clarifies whether kanban functionality is configured natively or depends on the plugin and is useful before enabling or debugging dispatcher behavior.

## Facts
- The terminal command ran in ~/.hermes with exit code 0 and no error.
- Root ~/.hermes/config.yaml has a kanban key at line 338, and the displayed block contained only the kanban header with no child keys shown.
- No root dispatcher key appeared in the inspected config output.
- The executed projects.yaml read showed projects: [] and project_order: [], despite the output header labeling it profiles.yaml.
- Only ~/.hermes/hermes-agent/plugins/kanban existed among the checked plugin paths.
- ~/.hermes/config.yaml references kanban_decomposer at line 52 and kanban at lines 338, 365, and 624.

## Concepts
- Hermes agent configuration
- kanban plugin
- dispatcher configuration
- YAML config inspection
- project registry

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/projects.yaml`
- `~/.hermes/hermes-agent/plugins/kanban`

_Importance: 3 · Confidence: 1_
