---
type: Search
title: Discovered cmd_use CD marker logic in projects.py
description: Searched for cd suppression, CD marker, --no-cd, and cmd_use patterns
resource: agentmemory://observation/obs_mtd9k4io_f7989ab35425
tags: ["CLI subcommand", "CD marker", "--no-cd flag", "プロジェクトレジストリ", "project registry", "search"]
timestamp: 2026-08-28T18:06:53.661665+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 4
confidence: 1
---
# Summary

A file search located the cmd_use implementation and its argparse registration in projects.py. The function links a session to a project and optionally emits a "CD: <path>" marker so the caller can change into the project directory; the --no-cd flag suppresses this marker for history-linking only. This reveals how the Hermes project registry manages per-session working directories.

## Facts
- File searched: /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- cmd_use function defined at line 590; sets the project the current session is 'in' for session history
- By default prints machine-parseable "CD: <path>" marker on its own line; calling agent reads it and cds into the project folder
- --no-cd flag links history only (registry + state.db cwd) without emitting the CD marker
- When --no-cd is used, prints "(cd suppressed — rerun without --no-cd to change working dir)"
- Argparser "use" subcommand at line 683 accepts --session, --note, and --no-cd arguments; set_defaults(func=cmd_use)
- Session id resolution order: --session arg > $HERMES_SESSION_ID > $HERMES_SESSION_KEY

## Concepts
- CLI subcommand
- CD marker
- --no-cd flag
- プロジェクトレジストリ
- project registry

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
