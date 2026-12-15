---
type: CommandRun
title: Git diff of SKILL documentation updates
description: Reviewing changes to Hermes workspace context and product research skills
resource: agentmemory://observation/obs_muqazx0z_f22312cfe631
tags: ["database constraints", "FTS triggers", "session migration", "unique index collision", "SQLite Full-Text Search", "commandrun"]
timestamp: 2026-10-02T01:47:52.688075+00:00
source: agentmemory
session_id: 20261001_204738_d98ba2
importance: 6
confidence: 1
---
# Summary

The user reviewed pending git changes for two skill files. The updates provide crucial technical guidance on session migration, database constraints (unique titles, message ID collisions), and how the Project sidebar integrates with session data.

## Facts
- Updated `skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md` with critical warnings about `scripts/session_move.py` not remapping message IDs.
- Identified potential collision risks with `sessions.title` due to its unique index (`idx_sessions_title_unique`).
- Noted that FTS (Full-Text Search) triggers fire automatically on message inserts, so manual rebuilding is unnecessary.
- Documented how to land migrated sessions in specific Projects sidebars via `sessions.cwd` and `profile_name` updates.
- Updated `skills/productivity/product-research/SKILL.md` version to 0.2.0 and expanded its scope to include OSS alternatives.

## Concepts
- database constraints
- FTS triggers
- session migration
- unique index collision
- SQLite Full-Text Search

## Files
- `skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`
- `skills/productivity/product-research/SKILL.md`

_Importance: 6 · Confidence: 1_
