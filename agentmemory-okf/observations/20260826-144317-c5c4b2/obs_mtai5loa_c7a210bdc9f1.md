---
type: CommandRun
title: Compared Hermes global and AI profile SQLite database schemas
description: exec_code inspected ~/.hermes/state.db and ~/.hermes/profiles/ai/state.db tables and columns
resource: agentmemory://observation/obs_mtai5loa_c7a210bdc9f1
tags: ["SQLite schema inspection", "Hermes state database", "profile database comparison", "commandrun"]
timestamp: 2026-08-26T19:44:14.070598+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

A Python script queried both the global Hermes state database and the AI profile state database using sqlite3, listing all tables and the columns of the sessions and messages tables. Both databases exist and share an identical schema for sessions and messages, with the global DB containing additional tables (delivery_obligations and extra FTS trigram tables) not present in the AI profile DB. This indicates the profile database is a subset or specialized schema of the global state store.

## Facts
- SOURCE(global): /Users/davec/.hermes/state.db exists=True
- TARGET(ai): /Users/davec/.hermes/profiles/ai/state.db exists=True
- Global tables: schema_version, sessions, messages, state_meta, compression_locks, gateway_routing, session_model_usage, async_delegations, system_prompts, delivery_obligations, session_turn_leases, gateway_hygiene_state, messages_fts and trigram variants, plus sqlite_sequence
- AI profile tables: schema_version, sessions, messages, state_meta, compression_locks, messages_fts variants, gateway_routing, session_model_usage, async_delegations, system_prompts, session_turn_leases, gateway_hygiene_state
- Global sessions columns (52): id, source, user_id, model, model_config, system_prompt, parent_session_id, started_at, ended_at, end_reason, message_count, tool_call_count, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens, cwd, billing_provider, billing_base_url, billing_mode, estimated_cost_usd, actual_cost_usd, cost_status, cost_source, pricing_version, title, api_call_count, handoff_state, handoff_platform, handoff_error, rewind_count, archived, session_key, chat_id, chat_type, thread_id, git_branch, git_repo_root, compression_failure_cooldown_until, compression_failure_error, display_name, origin_json, expiry_finalized, compression_fallback_streak, compression_ineffective_count, profile_name, pinned, system_prompt_hash, last_activity_at, last_activity_description, last_activity_provenance, last_read_at, title_source, git_metadata_generation, hidden
- AI profile sessions columns match global sessions columns exactly (same 52 columns, different order)
- Global messages columns: id, session_id, role, content, tool_call_id, tool_calls, tool_name, timestamp, token_count, finish_reason, reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items, platform_message_id, observed, active, compacted, effect_disposition, api_content, display_kind, display_metadata, _compressed_summary
- AI profile messages columns match global messages columns (output truncated but consistent)

## Concepts
- SQLite schema inspection
- Hermes state database
- profile database comparison

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
