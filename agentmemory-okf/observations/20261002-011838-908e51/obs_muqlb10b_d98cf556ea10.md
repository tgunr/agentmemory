---
type: FileRead
title: Read Projects Skill Documentation
description: Analyzing SKILL.md for the projects management skill
resource: agentmemory://observation/obs_muqlb10b_d98cf556ea10
tags: ["project registry", "hierarchical projects", "per-profile configuration", "slash commands", "productivity skill", "fileread"]
timestamp: 2026-10-02T06:36:27.224454+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 3
confidence: 1
---
# Summary

The user read the documentation for the 'projects' skill to understand its architecture, data storage, and available commands. This information is crucial for understanding how the agent can manage, track, and organize work using the project registry.

## Facts
- The 'projects' skill provides a per-profile registry for organizing work via projects.yaml.
- Data storage: ~/.hermes/projects.yaml for default or ~/.hermes/profiles/<name>/projects.yaml for specific profiles.
- Core management is handled by python3 ~/.hermes/skills/productivity/projects/scripts/projects.py.
- Supports hierarchical projects (parent/child relationships) and project relocation.
- Slash command `/projects` routes to subcommands like list, tree, create, move, show, and delete.

## Concepts
- project registry
- hierarchical projects
- per-profile configuration
- slash commands
- productivity skill

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 3 · Confidence: 1_
