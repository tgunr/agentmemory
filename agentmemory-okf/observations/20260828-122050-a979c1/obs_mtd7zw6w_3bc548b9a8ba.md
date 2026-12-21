---
type: CommandRun
title: Inspected Hermes state.db sessions table schema
description: Terminal query on ~/.hermes/profiles/cc/state.db revealed session tracking schema
resource: agentmemory://observation/obs_mtd7zw6w_3bc548b9a8ba
tags: ["SQLite database schema", "session tracking", "Hermes profiles", "billing and cost tracking", "compression state management", "git metadata", "commandrun"]
timestamp: 2026-08-28T17:23:10.134453+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

Inspected the SQLite state database used by Hermes to understand its session data model. The sessions table tracks rich metadata including token usage, billing, compression state, git context, and activity timestamps. No recent sessions were returned, suggesting the database may be new or sessions are not yet persisted.

## Facts
- Database exists at ~/.hermes/profiles/cc/state.db
- sessions table schema includes id, source, user_id, model, model_config, system_prompt, parent_session_id, started_at, ended_at, end_reason, message_count, tool_call_count, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens, cwd, billing_provider, billing_base_url, billing_mode, estimated_cost_usd, actual_cost_usd, cost_status, cost_source, pricing_version, title, api_call_count, handoff_state, handoff_platform, handoff_error, rewind_count, archived, session_key, chat_id, chat_type, thread_id, git_branch, git_repo_root, compression_failure_cooldown_until, compression_failure_error, display_name, origin_json, expiry_finalized, compression_fallback_streak, compression_ineffective_count, profile_name, pinned, system_prompt_hash, last_activity_at, last_activity_description, last_activity_provenance, last_read_at, title_source, git_metadata_generation, hidden
- Indexes exist on sessions(source), sessions(source, id), sessions(parent_session_id), sessions(started_at DESC)
- FOREIGN KEY constraint: parent_session_id REFERENCES sessions(id)
- Recent sessions query returned no rows; exit code was 1

## Concepts
- SQLite database schema
- session tracking
- Hermes profiles
- billing and cost tracking
- compression state management
- git metadata

## Files
- `~/.hermes/profiles/cc/state.db`

_Importance: 5 · Confidence: 1_
