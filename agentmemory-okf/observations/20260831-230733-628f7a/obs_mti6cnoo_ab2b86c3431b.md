---
type: FileRead
title: Read _insert_session_row method in hermes_state.py
description: Lines 5918-5984 of session management logic
resource: agentmemory://observation/obs_mti6cnoo_ab2b86c3431b
tags: ["SQL upsert with COALESCE backfill", "session lineage and compression fork inheritance", "IDOR scoping via chat_id/thread_id", "fileread"]
timestamp: 2026-09-01T04:35:57.283123+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

Read the _insert_session_row method which implements an idempotent session upsert. It backfills NULL session metadata via COALESCE on conflict so later bare gateway writes cannot clobber real enrichment, propagates parent lineage fields for child/compression-fork sessions, and stores chat/thread IDs for IDOR-safe resume. Understanding this is key to how sessions survive forks and compression without losing routing or project context.

## Facts
- Method _insert_session_row at /Users/davec/.hermes/hermes-agent/hermes_state.py performs INSERT ... ON CONFLICT(id) DO UPDATE on sessions table
- Upsert uses COALESCE to backfill NULL metadata (model, model_config, system_prompt, etc.) without overwriting existing non-NULL values
- chat_id/thread_id record messaging origin so gateway /resume can prove row ownership before switching (IDOR scoping)
- When parent_session_id is set and child row's cwd/git_repo_root/git_branch/profile_name are NULL, they are backfilled from parent row to prevent sidebar loss (#64709) and cross-profile session-jump bug
- For compression forks (parent end_reason='compression'), gateway origin columns (user_id, session_key, chat_id, chat_type, thread_id, display_name, origin_json) are inherited too (#59527)
- system_prompt is stored via _store_system_prompt; its hash is saved as system_prompt_hash

## Concepts
- SQL upsert with COALESCE backfill
- session lineage and compression fork inheritance
- IDOR scoping via chat_id/thread_id

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`

_Importance: 5 · Confidence: 1_
