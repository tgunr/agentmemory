---
type: discovery
title: Viewed productivity/projects skill details
description: skill_view for productivity/projects
resource: agentmemory://observation/obs_mtd6l5hb_f4eec1ea5835
tags: ["per-profile project registry", "Hermes skills", "/projects slash command", "project hierarchy nesting", "discovery"]
timestamp: 2026-08-28T16:43:42.714556+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view to inspect the productivity/projects skill, learning its capabilities, data location, CLI entry point, and slash command routing. This establishes how the agent can organize, track, and switch work using per-profile project registries managed through a Python script.

## Facts
- Skill name: projects (path: productivity/projects), version 1.0.0, MIT license, author Hermes Agent
- Data stored per-profile in ~/.hermes/projects.yaml or ~/.hermes/profiles/<name>/projects.yaml, overridable via $HERMES_PROJECT_FILE
- Manager script at ~/.hermes/skills/productivity/projects/scripts/projects.py supports list, tree, create, move, show, delete, and more
- Slash command /projects routes free-form instructions to matching subcommands; quick commands like /pl and /ptree can be added to config.yaml
- Supports project nesting/hierarchy, re-parenting, status/category/tag filtering, and session linking/unlinking
- Tags: projects, organization, productivity, workflow, registry; related skills: hermes-workspace-context, hermes-agent

## Concepts
- per-profile project registry
- Hermes skills
- /projects slash command
- project hierarchy nesting

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `~/.hermes/projects.yaml`
- `~/.zshrc`

_Importance: 3 · Confidence: 1_
