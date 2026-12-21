---
type: FileRead
title: Read projects.py cmd_use and CLI parser setup
description: Hermes project registry CLI: set active project and session cwd
resource: agentmemory://observation/obs_mtd8pjbm_e9a68395b924
tags: ["Hermes project registry", "Python argparse CLI", "session state management", "SQLite state.db", "de-duplicated registry links", "fileread"]
timestamp: 2026-08-28T17:43:06.512090+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 2
confidence: 1
---
# Summary

Read the projects.py implementation around cmd_use and the start of build_parser. cmd_use links a Hermes session to a selected project in the registry and updates the session cwd in state.db so the session is grouped under the project. The read also began showing CLI parser setup for list, show, create, and update, with output truncated before the full parser definition.

## Facts
- cmd_use(args, data) activates a project for the current session by linking the session to the project registry and updating the session cwd in state.db.
- Session id is resolved from args.session, then HERMES_SESSION_ID, then HERMES_SESSION_KEY; missing id exits with status 1 and a stderr message.
- Project lookup uses find_project(data, args.name); missing project exits with status 1 after printing project not found to stderr.
- Registry link is de-duplicated by session_id; new entries store session_id, linked UTC timestamp, and note, then save_registry writes the registry.
- If project path is set, _set_session_cwd(session_id, path) updates cwd; if path is missing, cwd is not updated and output notes to set --path first.
- cmd_use prints project name, link and cwd notes, path, AGENTS.md availability when present, and a cd instruction.
- build_parser defines the Hermes project CLI with a --file registry override and subcommands list, show, create, and update; the read output truncated during parser setup.

## Concepts
- Hermes project registry
- Python argparse CLI
- session state management
- SQLite state.db
- de-duplicated registry links

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 2 · Confidence: 1_
