---
type: discovery
title: Documented session migration pitfalls in hermes-workspace-context skill
description: Patch to the Hermes workspace-context skill warns against naive cross-profile session moves
resource: agentmemory://observation/obs_mupxb13b_80ac20569f2d
tags: ["Hermes profile session migration", "SQLite session store ID remapping", "FTS5 triggers", "project sidebar grouping", "skill documentation patch", "discovery"]
timestamp: 2026-10-01T19:24:36.548853+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 8
confidence: 1
---
# Summary

A patch to the hermes-workspace-context skill documents failure modes when moving sessions between Hermes profiles. It warns that session_move.py does not remap message IDs, that session titles have a unique index, and that FTS triggers handle indexing automatically. It also explains how to reassign cwd and profile_name so migrated sessions group under the correct sidebar project.

## Facts
- The skill_manage patch to hermes-workspace-context succeeded with operations_applied 1.
- session_move.py inserts messages.id verbatim around line 68 and does not remap IDs; moving sessions into a larger profile silently drops messages into the existing ID space, and collisions fail or corrupt.
- Before choosing a migration tool, compare ID ranges with SELECT MIN(id),MAX(id) FROM messages; on both state.db files; if min(src) <= max(dst), use a custom loop offsetting every source message id by OFFSET = max(dst_id)+1000, verified with OFFSET=200000.
- The session-organization skill snippet remaps IDs and is preferred for cross-profile batch moves.
- sessions.title has UNIQUE index idx_sessions_title_unique ON sessions(title) WHERE title IS NOT NULL; generic titles such as "Bot Chat" and auto-generated "<same prompt> #2" collide across profiles; check the target with SELECT title FROM sessions WHERE title IN (<src titles>) and suffix collisions such as "Bot Chat (develop 2)", keeping originals unique within the source too.
- FTS triggers fire automatically on INSERT INTO messages (messages_fts_insert, messages_fts_trigram_insert, plus display/uid triggers); do not hand-rebuild messages_fts after a normal insert; verify with SELECT COUNT(*) FROM messages_fts WHERE messages_fts MATCH '<term>'.
- Sidebar grouping matches sessions to projects by sessions.cwd or git_repo_root falling under project_folders.path; there is no project column on sessions. To land migrated sessions in one sidebar project, UPDATE sessions SET cwd='<project_root>' AND profile_name='<target>' for moved ids, and register the project via hermes_cli.projects_db.connect() plus create_project()/add_folder().
- The live gateway reads the per-profile store resolvable by projects_db_path(); on default that is ~/.hermes/projects.db, while ~/.hermes/profiles/default/projects.db is empty and unused; moved sessions must have profile_name rewritten to the target or they show the source profile's name.

## Concepts
- Hermes profile session migration
- SQLite session store ID remapping
- FTS5 triggers
- project sidebar grouping
- skill documentation patch

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py`

_Importance: 8 · Confidence: 1_
