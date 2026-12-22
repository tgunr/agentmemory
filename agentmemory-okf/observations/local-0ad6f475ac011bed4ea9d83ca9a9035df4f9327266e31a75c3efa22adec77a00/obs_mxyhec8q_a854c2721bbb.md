---
type: CommandRun
title: Fetched hermes-agent projects and folders documentation
description: curl retrieved the first 200 lines of projects-and-folders.md from NousResearch/hermes-agent
resource: agentmemory://observation/obs_mxyhec8q_a854c2721bbb
tags: ["hermes-agent project CLI", "SQLite project store", "slug generation and collision handling", "path to project resolution", "active project pointer", "commandrun"]
timestamp: 2026-12-22T09:08:19.706031+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 5
confidence: 1
---
# Summary

Fetched documentation describing the hermes project CLI and its underlying SQLite-backed project store. The docs cover project/folder semantics, slug generation, primary folder rules, active project pointers, archiving behavior, and path-to-project resolution. This defines how the desktop sidebar groups chats and how kanban worktrees anchor to repos.

## Facts
- Command: curl -sL --max-time 30 https://raw.githubusercontent.com/NousResearch/hermes-agent/main/skills/autonomous-ai-agents/hermes-agent/references/projects-and-folders.md | head -200
- Projects live in a per-profile SQLite store at $HERMES_HOME/projects.db (~/.hermes by default, %LOCALAPPDATA%\hermes on Windows)
- CLI subcommands: create, list, show, add-folder, remove-folder, rename, set-primary, use, archive/restore, bind-board
- Slugs are derived from names (lowercased, non-alphanumerics collapsed to -, capped at 64 chars); invalid slug exits code 2; duplicate slugs get numeric suffixes
- One project per primary folder; create refuses a primary path already owned by another non-archived project
- Active project is a per-profile pointer (marked with * in list), not a scope for kanban tasks or chat workspaces
- Archived projects are hidden from list unless --all, stop claiming folders for path resolution, but still resolve by id or slug

## Concepts
- hermes-agent project CLI
- SQLite project store
- slug generation and collision handling
- path to project resolution
- active project pointer

## Files
- `$HERMES_HOME/projects.db`
- `~/.hermes`

_Importance: 5 · Confidence: 1_
