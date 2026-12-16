---
type: discovery
title: Skill Discovery: hermes-session-hygiene
description: Maintenance procedures for Hermes session stores
resource: agentmemory://observation/obs_mtaj9dpe_c33e747ed623
tags: ["SQLite maintenance", "session management", "data hygiene", "Hermes", "state.db", "discovery"]
timestamp: 2026-08-26T20:15:09.981981+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 5
confidence: 1
---
# Summary

Discovered the 'hermes-session-hygiene' skill which provides protocols for cleaning up the Hermes SQLite session store. It details how to prune empty stub sessions and title substantive untitled sessions while maintaining data integrity via backups and parent-link nullification.

## Facts
- Target database: `state.db` (located at `~/.hermes/state.db` or per-profile paths).
- Pruning criteria: Sessions with 0 or 1 real messages are considered stubs.
- Titling criteria: Sessions with ≥2 real messages and no title should be batch-titled.
- Safety requirement: Must backup `state.db` before destructive operations.
- Safety requirement: Must null `parent_session_id` for children of stubs to prevent orphaning sessions.
- Important distinction: This is orthogonal to `projects.db` and AgentMemory (service on :3111).
- Data integrity: Use live `messages` row count rather than cached `sessions.message_count`.

## Concepts
- SQLite maintenance
- session management
- data hygiene
- Hermes
- state.db

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
