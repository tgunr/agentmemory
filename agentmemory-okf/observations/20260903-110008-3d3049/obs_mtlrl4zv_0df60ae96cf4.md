---
type: discovery
title: Inspect Hermes state database schema
description: Examining the sessions table structure in ~/.hermes/state.db
resource: agentmemory://observation/obs_mtlrl4zv_0df60ae96cf4
tags: ["SQLite schema", "Token usage tracking", "Session management", "Cost estimation", "discovery"]
timestamp: 2026-09-03T16:53:43.425881+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The user executed commands to make a usage script executable and inspected the SQLite schema for the Hermes state database. This reveals how session data, token usage, and cost metrics are persisted.

## Facts
- The 'sessions' table tracks metadata including token usage (input, output, cache, reasoning), cost (estimated/actual), and session hierarchy via parent_session_id.
- Schema includes fields for git metadata (git_branch, git_repo_root) and compression state (compression_failure_cooldown_until, compression_ineffective_count).
- Indexes are present for source, session_key, handoff_state, and system_prompt_hash.
- The script ~/.hermes/scripts/kilo_usage.py was made executable.

## Concepts
- SQLite schema
- Token usage tracking
- Session management
- Cost estimation

## Files
- `~/.hermes/state.db`
- `~/.hermes/scripts/kilo_usage.py`

_Importance: 5 · Confidence: 1_
