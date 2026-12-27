---
type: discovery
title: Viewed "projects" skill documentation
description: Generic per-profile project registry for organizing and tracking work
resource: agentmemory://observation/obs_mtd8dawf_73176bd90628
tags: ["project registry", "per-profile data", "hierarchical projects", "slash command routing", "workflow organization", "discovery"]
timestamp: 2026-08-28T17:33:35.723685+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the full documentation for the "projects" skill, a generic per-profile project registry. It covers data location, the manager script entry point, quick command reference, and slash command usage for creating, listing, moving, and annotating projects. The output was truncated mid-content but contained enough to understand the skill's purpose and API.

## Facts
- Skill name: productivity/projects, version 1.0.0, author Hermes Agent, license MIT
- Tags: projects, organization, productivity, workflow, registry; related skills: hermes-workspace-context, hermes-agent
- Registry data lives per-profile: ~/.hermes/projects.yaml for default, ~/.hermes/profiles/<name>/projects.yaml for named profiles; override via $HERMES_PROJECT_FILE
- All operations go through python3 ~/.hermes/skills/productivity/projects/scripts/projects.py
- Slash command /projects routes subcommands (list, tree, create, move, show, delete, etc.) through the agent
- Supports hierarchical nesting of projects (parent/child), re-parenting with folder relocation, status/category/tag filtering, session linking
- Platforms: linux, macos, windows

## Concepts
- project registry
- per-profile data
- hierarchical projects
- slash command routing
- workflow organization

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `~/.hermes/projects.yaml`

_Importance: 3 · Confidence: 1_
