---
type: Search
title: Session search for "update storage new format command"
description: Search surfaced prior "Project Management Skill Setup" session with projects skill command reference
resource: agentmemory://observation/obs_mt4o0u6y_fe4e53beb28e
tags: ["session_search", "project registry", "projects skill", "SQLite storage", "YAML registry", "CLI command reference", "Hermes profiles", "search"]
timestamp: 2026-08-22T17:41:52.471330+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 4
confidence: 1
---
# Summary

A session search for "update storage new format command" matched a July 4, 2026 TUI session where the "projects" skill was invoked, returning the skill's documentation. The docs describe a dual-backend project registry (SQLite ~/.hermes/projects.db for the Hermes Desktop sidebar, per-profile YAML projects.yaml) accessed through a single Python manager script with list/show/create/update/delete commands. This is relevant because the "update" command and storage format details are the likely target of the user's current work on storage format changes.

## Facts
- session_search executed with mode "discover", detail "adaptive", limit 5, query "update storage new format command"
- Returned success: true; top hit was session 20260704_085129_dfdb7b, source "tui", model "gemma4:12b-mlx", titled "Project Management Skill Setup", dated July 04, 2026 08:51 AM
- Match was on a user message (id 16120) that invoked the "projects" skill and contained its full instructions
- Skill "projects" v1.0.0 by Hermes Agent (MIT, linux/macos/windows) is a per-profile project registry backed by SQLite for the Hermes Desktop sidebar plus per-profile YAML registries
- Data locations: global registry at ~/.hermes/projects.db using "projects" + "project_folders" tables (multi-folder per project, read by sidebar); per-profile registry at ~/.hermes/projects.yaml or ~/.hermes/profiles/<name>/projects.yaml
- Env overrides: $HERMES_PROFILE and $HERMES_PROJECT_FILE (set both together for profile-specific registries); HERMES_PROJECT_FILE also used for tests/custom locations
- Manager script path: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py [options] <command> [args]; suggested shell wrapper: proj() { python3 ~/.hermes/skills/productivity/projects/scripts/projects.py "$@"; }
- Command reference includes: list [--status S] [--category C] [--tag T] [--archived]; show <name> (includes linked sessions); create <name> [-d desc] [-c cat] [-t tags] [--path /dir]; update <name> [-d desc] [-c cat] [-t tags] [--path /dir] [--status S]; delete <na... (truncated)
- Related skills listed: hermes-workspace-context, hermes-agent, file-organizer

## Concepts
- session_search
- project registry
- projects skill
- SQLite storage
- YAML registry
- CLI command reference
- Hermes profiles

## Files
- `~/.hermes/projects.db`
- `~/.hermes/projects.yaml`
- `~/.hermes/profiles/<name>/projects.yaml`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
