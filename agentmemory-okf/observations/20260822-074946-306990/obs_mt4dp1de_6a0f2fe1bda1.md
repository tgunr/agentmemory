---
type: CommandRun
title: Inspected Hermes profile and plugin directories
description: Terminal listing showed the agentmemory_observer plugin under the default profile
resource: agentmemory://observation/obs_mt4dp1de_6a0f2fe1bda1
tags: ["Hermes profiles", "plugins directory", "agentmemory_observer", "filesystem inspection", "commandrun"]
timestamp: 2026-08-22T12:52:45.743865+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 2
confidence: 1
---
# Summary

A terminal listing inspected the Hermes default profile and its plugins folder. It confirmed an installed agentmemory_observer plugin and several profile-level config, database, skills, and workspace entries, providing context for further Hermes configuration or debugging.

## Facts
- The command exited with code 0.
- ~/.hermes/profiles/default/plugins/ exists and contains the agentmemory_observer directory.
- ~/.hermes/profiles/default/ contains config.yaml, config.yaml.bak.agentmemory-fix, projects.db (40960 bytes), projects.yaml (4989 bytes), skills/, state.db (0 bytes), and workspace/.
- The agentmemory_observer plugin directory was last modified Jul 17 19:24, while the profile directory was last modified Aug 19 15:56.

## Concepts
- Hermes profiles
- plugins directory
- agentmemory_observer
- filesystem inspection

## Files
- `~/.hermes/profiles/default/plugins/agentmemory_observer`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/default/config.yaml.bak.agentmemory-fix`
- `~/.hermes/profiles/default/projects.db`
- `~/.hermes/profiles/default/projects.yaml`
- `~/.hermes/profiles/default/state.db`

_Importance: 2 · Confidence: 1_
