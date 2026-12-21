---
type: Observation
title: Reviewed projects skill: per-profile project registry
description: Skill overview for organizing work into named, hierarchical projects in Hermes
resource: agentmemory://observation/obs_mtd7a9b6_0e9c5ec2de84
tags: ["project registry", "projects.yaml", "Hermes profile", "hierarchical projects", "CLI manager script", "slash commands", "session linking", "observation"]
timestamp: 2026-08-28T17:03:14.076556+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

The agent loaded the productivity/projects skill to understand how Hermes organizes work into named and hierarchical projects. The skill defines a per-profile YAML registry and a Python CLI for managing projects, including nesting, re-parenting with folder synchronization, and session linking. This context is useful for future project-tracking and workspace-context tasks.

## Facts
- The skill provides a generic per-profile project registry with create, list, switch, annotate, delete, archive, and filtering by status and category.
- Registry data lives in a single projects.yaml per profile: ~/.hermes/projects.yaml for the default profile, or ~/.hermes/profiles/<name>/projects.yaml for a named profile, overridable with $HERMES_PROJECT_FILE.
- All operations go through the manager script: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py [options] <command> [args], optionally wrapped in a shell function named proj.
- Key commands include list with --status, --category, --tag, and --archived flags; tree for showing the parent-to-child hierarchy; create with optional --parent; move for re-parenting and relocating the project folder on disk; and show, delete, and related subcommands.
- Projects can be nested hierarchically, such as a parent project holding general knowledge with subprojects, and moving/re-parenting keeps the on-disk folder in sync.
- A /projects slash command routes free-form or subcommand requests to this skill, with examples like /projects list, /projects tree, /projects create, /projects move, and /projects show; quick aliases may be configured in config.yaml.
- The skill can detect the current project from the working directory, link or unlink sessions to projects, and answer what has been done on a project or what was last done.
- Related skills are hermes-workspace-context and hermes-agent; the skill is tagged projects, organization, productivity, workflow, and registry, version 1.0.0, MIT licensed.

## Concepts
- project registry
- projects.yaml
- Hermes profile
- hierarchical projects
- CLI manager script
- slash commands
- session linking

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_
