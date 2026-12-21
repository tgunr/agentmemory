---
type: FileRead
title: Projects cross-profile migration reference read
description: Read projects-cross-profile-move.md detailing SQLite project relocation between Hermes profiles
resource: agentmemory://observation/obs_muqlfo57_ea96503bd4f9
tags: ["SQLite per-profile database migration", "Hermes Desktop projects sidebar", "projects.db relocation", "fileread"]
timestamp: 2026-10-02T06:40:03.833074+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

Read the cross-profile project migration reference document for Hermes Desktop. It documents a validated SQLite-based technique for relocating projects between per-profile projects.db stores, including a reusable Python runner script, dedup rules for duplicate entries, guidance on handling non-profile targets as renames, and the requirement to fully restart Hermes Desktop after edits because the sidebar tree is cached in the gateway child process.

## Facts
- Hermes Desktop Projects sidebar uses per-profile SQLite at ~/.hermes/profiles/<name>/projects.db; legacy global ~/.hermes/projects.db is not read by the live gateway
- Migration technique: open source and target DB connections, SELECT projects row from source, INSERT OR REPLACE into target, then copy project_folders rows, optionally delete from source
- Reusable runner script: scripts/move_projects_between_dbs.py with flags --name-like, --slug, --rename, --delete, --dry-run; always back up both DBs first
- Dedup rule: keep descriptive project entries (e.g. "Comfy" with description/icon) over bare duplicates (e.g. "AI/Comfy") pointing to same path
- If target is not a profile name, treat as in-profile rename (e.g. AI/AgentMemory → agentmemory within ai profile) rather than profile switch
- Do not move projects into default profile to make them visible everywhere; projects are per-profile and global terminal.cwd pinning is rejected
- After edits, fully quit and relaunch Hermes Desktop then switch to target profile; profile switch alone does not reload cached sidebar tree
- SQLite LIKE is case-insensitive for ASCII; use --slug for exact case-safe matching; moving projects does not retag sessions

## Concepts
- SQLite per-profile database migration
- Hermes Desktop projects sidebar
- projects.db relocation

## Files
- `/Users/davec/.hermes/profiles/designer/skills/autonomous-ai-agents/hermes-workspace-context/references/projects-cross-profile-move.md`

_Importance: 5 · Confidence: 1_
