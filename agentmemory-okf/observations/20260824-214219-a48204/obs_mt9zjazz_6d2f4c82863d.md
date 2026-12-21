---
type: Error
title: Blocked skill write: hermes-session-hygiene not curator-managed
description: Autonomous skill write to references/session-transfer.md refused by skill curation guardrail
resource: agentmemory://observation/obs_mt9zjazz_6d2f4c82863d
tags: ["skill curation / curator adoption", "Hermes agent skills", "session transfer between profiles", "SQLite state.db migration", "profile_name column", "FTS5 rebuild", "error"]
timestamp: 2026-08-26T11:03:00.717185+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 4
confidence: 1
---
# Summary

An attempt to write a session-transfer guide into the hermes-session-hygiene skill failed because autonomous curation only operates on curator-managed skills. The block is a policy guardrail, not a content problem; the fix is explicit user adoption of the skill. The draft content itself is valid operational guidance about SQLite profile migration.

## Facts
- Attempted skill_manage action=write_file to references/session-transfer.md for skill 'hermes-session-hygiene'.
- Write was refused: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation.
- Required remediation: run `hermes curator adopt hermes-session-hygiene` to opt the skill into curation.
- The intended document describes moving a session and its messages between profile state.db files (default ~/.hermes/state.db, named ~/.hermes/profiles/<name>/state.db).
- Key schema detail: association column is sessions.profile_name (no column named 'profile'); setting it makes a session show under a profile in session_search/sidebar.
- Documented procedure preserves the original session ID (do not regenerate, or message foreign keys orphan), inserts messages with INSERT OR IGNORE, and runs `hermes gateway restart` after the move; best-effort FTS rebuild into messages_fts.

## Concepts
- skill curation / curator adoption
- Hermes agent skills
- session transfer between profiles
- SQLite state.db migration
- profile_name column
- FTS5 rebuild

## Files
- `references/session-transfer.md`

_Importance: 4 · Confidence: 1_
