---
type: FileRead
title: Read _insert_session_row upsert logic in hermes_state.py
description: Inspected session persistence and lineage backfill code around lines 5918-5984
resource: agentmemory://observation/obs_mti6lo2l_03df28ae2ba5
tags: ["Python SQLite session persistence", "INSERT ON CONFLICT upsert", "COALESCE NULL backfill", "session lineage and compression forks", "gateway /resume IDOR scoping", "fileread"]
timestamp: 2026-09-01T04:42:57.689663+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

The read exposed how hermes_state.py persists sessions and enriches NULL metadata and lineage fields during upserts. This protects gateway sessions from missing model or billing data and keeps child sessions tied to the correct working directory, profile, and routing context. The behavior is relevant to session continuity, project sidebar membership, and isolation checks.

## Facts
- Read 80 lines starting at offset 5918 from /Users/davec/.hermes/hermes-agent/hermes_state.py; output was truncated before the full SQL UPDATE statement.
- The _insert_session_row method inserts into the sessions table with fields including id, source, user_id, session_key, chat_id, chat_type, thread_id, model, model_config, system_prompt, system_prompt_hash, parent_session_id, cwd, profile_name, git_repo_root, origin_json, display_name, and started_at.
- It uses an INSERT ... ON CONFLICT(id) DO UPDATE with COALESCE to fill NULL model and billing metadata without overwriting values already written by an earlier writer.
- The docstring explains that the gateway creates a bare session row before the agent exists, so a plain INSERT OR IGNORE would drop later model, model_config, and system_prompt enrichment.
- chat_id and thread_id record the messaging origin so gateway /resume can verify a persisted inactive row belongs to the caller's chat or thread before switching, addressing IDOR scoping.
- When parent_session_id is set, the child cwd, git_repo_root, git_branch, and profile_name are backfilled from the parent if still NULL, preventing compression forks from losing their working directory or being aggregated under the default profile.
- For compression forks where the parent ended with end_reason='compression', gateway origin columns such as user_id, session_key, chat_id, chat_type, thread_id, display_name, and origin_json are inherited to preserve routing mapping after a crash.

## Concepts
- Python SQLite session persistence
- INSERT ON CONFLICT upsert
- COALESCE NULL backfill
- session lineage and compression forks
- gateway /resume IDOR scoping

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`

_Importance: 3 · Confidence: 1_
