---
type: discovery
title: Skill Discovery: hermes-session-hygiene
description: Maintenance procedures for Hermes session SQLite databases
resource: agentmemory://observation/obs_mvzfe8de_5f0d531195b3
tags: ["database hygiene", "SQLite maintenance", "session management", "data integrity", "hermes session hygiene", "discovery"]
timestamp: 2026-11-02T15:40:36.960597+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

The agent discovered a specialized maintenance skill for cleaning up Hermes session stores. This skill provides specific SQLite queries and Python logic to prune clutter and organize session history safely via backups and parent-link management.

## Facts
- Targets `state.db` (global: `~/.hermes/state.db` or per-profile: `~/.hermes/profiles/<profile>/state.db`)
- Performs pruning of empty stub sessions (0-1 real messages) and batch-titling of substantive untitled sessions
- Identifies a risk where sessions might branch from stubs; requires nulling `parent_session_id` before deletion to prevent orphaning
- Emphasizes using live `messages` row counts rather than the potentially drifted `sessions.message_count` column
- Is orthogonal to `projects.db` and AgentMemory (service on :3111)

## Concepts
- database hygiene
- SQLite maintenance
- session management
- data integrity
- hermes session hygiene

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
