---
type: CommandRun
title: Inspected opencode session SQLite schema and sample rows
description: queried ~/.local/share/opencode/opencode.db session table
resource: agentmemory://observation/obs_muxu6nul_5db6cce58c8c
tags: ["SQLite database schema", "opencode session table", "token usage tracking", "commandrun"]
timestamp: 2026-10-07T08:19:23.324424+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

Ran sqlite3 against the opencode local database to inspect the session table schema and fetch two sample rows. The schema reveals session tracking with project/workspace hierarchy, slug/directory/path identifiers, token usage broken down by input/output/reasoning, cost accumulation, and embedded model metadata. This establishes the underlying data structure for session history and usage tracking in opencode.

## Facts
- Database path: ~/.local/share/opencode/opencode.db
- Table `session` schema includes: id (text PK), project_id, workspace_id, parent_id, slug, directory, path, title, version, share_url, summary_additions/deletions/files/diffs, metadata, cost (real default 0), tokens_input/output/reasoning (integer default 0)
- Sample row: ses_07f6ce93affePvPAGxraPu6G1d, project 483a92d6..., slug "brave-garden", dir "/Volumes/AI/agentmemory", title "Using agentmemory with opencode", version "local", cost 0.0, tokens_input 297087, tokens_output 3057, tokens_reasoning 1771
- Sample row metadata: {"id":"big-pickle","providerID":"opencode","variant":"default"} with timestamps 1784568551109 / 1784578487455
- Exit code 0, no error

## Concepts
- SQLite database schema
- opencode session table
- token usage tracking

## Files
- `~/.local/share/opencode/opencode.db`

_Importance: 4 · Confidence: 1_
