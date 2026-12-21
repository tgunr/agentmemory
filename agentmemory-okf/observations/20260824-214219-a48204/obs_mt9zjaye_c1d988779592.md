---
type: Error
title: Skill patch refused: hermes-session-hygiene is not curator-managed
description: Attempted autonomous patch to add a session-transfer section to a user-owned skill; blocked by curator policy.
resource: agentmemory://observation/obs_mt9zjaye_c1d988779592
tags: ["skill curation policy", "curator-managed skills", "hermes session hygiene", "SQLite sessions schema", "profile_name column", "FTS index rebuild", "session transfer", "copy-and-relabel", "error"]
timestamp: 2026-08-26T11:03:00.659027+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 5
confidence: 1
---
# Summary

An autonomous curator attempted to patch the user-owned skill hermes-session-hygiene to document session transfer between Hermes profiles. The patch was blocked by policy because the skill has created_by=None and is not curator-managed. The intended content captures a useful schema fact about the profile_name column and a reusable transfer script, but it was not written to the skill.

## Facts
- Attempted action: skill_manage patch on skill 'hermes-session-hygiene', inserting a new section 8 "Transfer a session to another profile" after the existing production-scanner bullet about ~/.hermes/scripts/unfinished_session_audit.py (cron 0 2 * * *, Apple Reminders, remindctl TCC gotcha).
- Patch was refused: "Refusing background curator patch for skill 'hermes-session-hygiene': the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation."
- Suggested remedy: run `hermes curator adopt hermes-session-hygiene` to opt the skill into curator management.
- New content defines a copy-and-relabel session transfer (not a delete): source row relabeled to target profile so it leaves the old sidebar, and a copy of session plus messages written into the target DB.
- Key schema fact: profile association is the `profile_name` column on `sessions`, not a column named `profile`; setting it makes the session appear under the target profile in session_search / sidebar.
- Reusable script: `scripts/transfer_session.py <SESSION_ID> <TARGET_PROFILE> [SOURCE_PROFILE=default]`, e.g. `python3 ~/.hermes/skills/autonomous-ai-agents/hermes-session-hygiene/scripts/transfer_session.py 20260826_035235_b6afaf ai`; it copies the session row plus messages, relabels the source, and best-effort rebuilds the target FTS index.
- Documented pitfalls: named profiles live under ~/.hermes/profiles/<name>/state.db while the global store is ~/.hermes/state.db, so do not transfer INTO default unless the global store is intended; FTS rebuild can throw a non-fatal "SQL logic error" leaving full-text search temporarily stale; the session ID is stable across the move (same `id` in both DBs), so never generate a new one or message foreign keys become orphaned.
- Post-transfer step: restart the gateway/desktop (`hermes gateway restart`) so the sidebar reflects the move; both DBs must share the same sessions/messages schema (Hermes keeps them in sync).

## Concepts
- skill curation policy
- curator-managed skills
- hermes session hygiene
- SQLite sessions schema
- profile_name column
- FTS index rebuild
- session transfer
- copy-and-relabel

## Files
- `~/.hermes/scripts/unfinished_session_audit.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-session-hygiene/scripts/transfer_session.py`

_Importance: 5 · Confidence: 1_
