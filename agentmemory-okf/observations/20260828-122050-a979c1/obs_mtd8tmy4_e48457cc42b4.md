---
type: Observation
title: Loaded projects skill for per-profile project registry
description: Skill documentation retrieved via skill_view for Hermes Agent projects management
resource: agentmemory://observation/obs_mtd8tmy4_e48457cc42b4
tags: ["Hermes Agent skills", "project registry", "projects.yaml", "per-profile configuration", "/projects slash command routing", "hierarchical project tree", "CLI subcommand pattern", "observation"]
timestamp: 2026-08-28T17:46:17.832992+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 2
confidence: 1
---
# Summary

The agent loaded the "projects" skill to learn how to organize work into named, nested projects across any domain. The skill defines a per-profile YAML registry and a CLI manager with /projects routing, which matters for tracking sessions and project context.

## Facts
- Skill "projects" version 1.0.0 by Hermes Agent, MIT license, tagged organization/productivity/workflow/registry.
- Registry is a single projects.yaml per profile: ~/.hermes/projects.yaml for default, or ~/.hermes/profiles/<name>/projects.yaml for named profiles; $HERMES_PROJECT_FILE overrides the path.
- All operations run through the manager script: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py [options] <command> [args].
- The /projects slash command loads this skill and routes free-form input to matching subcommands such as list, tree, create, move, show, and delete.
- list supports filters --status, --category, --tag, and --archived; tree supports --status and --archived; create supports --parent; move re-parents and relocates the folder.
- Skill supports nested project hierarchies, linking/unlinking sessions, switching to a project working directory, and filtering by status/category/tag.
- Convenience shell function: proj() { python3 ~/.hermes/skills/productivity/projects/scripts/projects.py "$@"; }.

## Concepts
- Hermes Agent skills
- project registry
- projects.yaml
- per-profile configuration
- /projects slash command routing
- hierarchical project tree
- CLI subcommand pattern

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `~/.hermes/projects.yaml`

_Importance: 2 · Confidence: 1_
