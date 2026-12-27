---
type: CommandRun
title: Grep for profile resolution logic in hermes_cli source
description: Searched hermes_cli/ for active profile selection and HERMES_PROFILE usage
resource: agentmemory://observation/obs_mtf9ucf1_874fe0eaae89
tags: ["profile resolution", "active profile selection", "HERMES_PROFILE environment variable", "Python CLI source code analysis", "commandrun"]
timestamp: 2026-08-30T03:50:22.809661+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A terminal grep of the hermes_cli/ source directory identified where profile resolution logic lives. The search showed profile directory handling (profile_dir) is the most frequent concept (269 occurrences), and the active profile selection logic is concentrated in hermes_cli/kanban_decompose.py and hermes_cli/config_defaults.py, both of which reference orchestrator_profile.

## Facts
- profile_dir appears 269 times, active_profile 81 times, def resolve 54 times, HERMES_PROFILE 15 times
- def get_profile and def active each appear 7 times; orchestrator_profile appears 5 times
- Source files containing orchestrator_profile: hermes_cli/kanban_decompose.py and hermes_cli/config_defaults.py

## Concepts
- profile resolution
- active profile selection
- HERMES_PROFILE environment variable
- Python CLI source code analysis

## Files
- `hermes_cli/kanban_decompose.py`
- `hermes_cli/config_defaults.py`

_Importance: 4 · Confidence: 1_
