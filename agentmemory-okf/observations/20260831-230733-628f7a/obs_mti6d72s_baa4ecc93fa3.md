---
type: CommandRun
title: Inspected Hermes state.db sessions/messages schema
description: Queried SQLite tables and columns for sessions and messages
resource: agentmemory://observation/obs_mti6d72s_baa4ecc93fa3
tags: ["SQLite schema", "Hermes state database", "session persistence", "commandrun"]
timestamp: 2026-09-01T04:36:22.414468+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

Queried the Hermes state database to inspect its table list and the full column definitions of the sessions and messages tables. This reveals the persistence schema for session metadata, billing/token accounting, handoff state, and message storage including compression and observed/active flags.

## Facts
- Database path: /Users/davec/.hermes/state.db
- Tables include sessions, messages, messages_fts (+trigram), async_delegations, compression_locks, delivery_obligations, gateway_*, schema_version, session_model_usage, session_turn_leases, state_meta, system_prompts, sqlite_sequence
- sessions columns: id, source, user_id, model, model_config, system_prompt, parent_session_id, started_at, ended_at, end_reason, message_count, tool_call_count, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens, cwd, billing_provider, billing_base_url, billing_mode, estimated_cost_usd, actual_cost_usd, cost_status, cost_source, pricing_version, title, api_call_count, handoff_state, handoff_platform, handoff_error, rewind_count, archived, session_key, chat_id, chat_type, thread_id, git_branch, git_repo_root, compression_failure_cooldown_until, compression_failure_error, display_name, origin_json, expiry_finalized, compression_fallback_streak, compression_ineffective_count, profile_name, pinned, system_prompt_hash, last_activity_at, last_activity_description, last_activity_provenance, last_read_at, title_source, git_metadata_generation, hidden
- messages columns: id, session_id, role, content, tool_call_id, tool_calls, tool_name, timestamp, token_count, finish_reason, reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items, platform_message_id, observed, active, compacted, effect_disposition, api_content, display_kind, display_metadata, _compressed_summary

## Concepts
- SQLite schema
- Hermes state database
- session persistence

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
