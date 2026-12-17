---
type: FileRead
title: Reference Guide: Moving Sidebar Projects
description: Technical procedure for remapping Hermes session data in SQLite
resource: agentmemory://observation/obs_muqlfo57_223ddac57c16
tags: ["SQLite database migration", "Hermes session data", "cwd remapping", "state.db", "fileread"]
timestamp: 2026-10-02T06:40:03.832790+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 7
confidence: 1
---
# Summary

The file provides a precise workflow for remapping Hermes session/chat data between "projects" in the desktop sidebar. It emphasizes that "moving a project" refers to changing the associated `cwd` in the SQLite database rather than moving physical files on disk.

## Facts
- Sidebar projects are derived from the `cwd` column in the `sessions` table of `~/.hermes/state.db`.
- Moving a project is a SQL `UPDATE` operation on `sessions.cwd`, not a filesystem move.
- Searching `projects.db` or `workspaces.json` for sidebar nodes is a red herring.
- The Desktop app caches the project tree; a full relaunch is required after database edits.
- Updating `sessions.cwd` does not require updating `messages_fts` as triggers handle consistency.

## Concepts
- SQLite database migration
- Hermes session data
- cwd remapping
- state.db

## Files
- `/Users/davec/.hermes/profiles/designer/skills/autonomous-ai-agents/hermes-workspace-context/references/move-sidebar-project-sessions.md`

_Importance: 7 · Confidence: 1_
