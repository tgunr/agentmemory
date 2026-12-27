---
type: discovery
title: hermes-session-hygiene skill content retrieved
description: Quarterly cleanup skill for Hermes session stores (state.db)
resource: agentmemory://observation/obs_mtfzfpet_96e71e849b4e
tags: ["session hygiene", "SQLite state.db cleanup", "prune empty stub sessions", "batch-title sessions", "Hermes profile management", "discovery"]
timestamp: 2026-08-30T15:46:49.825484+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Retrieved the full content of the hermes-session-hygiene skill, which documents a recurring maintenance procedure for Hermes SQLite session stores. It covers pruning empty stub sessions with safety steps (backup, parent-link nulling), batch-titling untitled substantive sessions, and a profile/session audit. The skill emphasizes using live message counts over cached counts and explicitly excludes Projects and AgentMemory from pruning.

## Facts
- Skill name: hermes-session-hygiene, version 1.0.0, author davec
- Two main jobs: prune empty stub sessions (0-1 real messages) and batch-title untitled substantive sessions (≥2 real messages, no title)
- Target DBs: ~/.hermes/state.db (global) or ~/.hermes/profiles/<profile>/state.db (per-profile)
- Audit must use live messages row count, not cached sessions.message_count column (can drift)
- Prune safety: backup DB first, null parent_session_id on real child sessions before deleting stubs
- Scope is orthogonal to Projects (projects.db) and AgentMemory (port :3111) — those are not pruned
- Safety checks include: backup, dangling-parent cleanup, AgentMemory liveness

## Concepts
- session hygiene
- SQLite state.db cleanup
- prune empty stub sessions
- batch-title sessions
- Hermes profile management

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
