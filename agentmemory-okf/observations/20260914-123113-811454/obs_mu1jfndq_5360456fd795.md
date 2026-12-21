---
type: FileRead
title: Read Hermes Session Hygiene skill documentation
description: SKILL.md showing lines 1-30 of 210, truncated
resource: agentmemory://observation/obs_mu1jfndq_5360456fd795
tags: ["SQLite session store hygiene", "state.db session pruning", "batch session titling", "データベースクリーンアップ", "fileread"]
timestamp: 2026-09-14T17:49:49.211380+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

Read the first 30 lines of the Hermes Session Hygiene skill documentation. The skill defines two maintenance jobs for SQLite state.db session logs plus a profile/session audit, with documented safety checks to prevent data loss. The file was truncated, requiring offset=31 to continue reading.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-session-hygiene/SKILL.md
- Skill name: hermes-session-hygiene, version 1.0.0, author davec
- Purpose: quarterly cleanup of Hermes session stores — prune empty stub sessions (0–1 real messages), batch-title untitled substantive sessions (≥2 messages)
- Works with SQLite state.db; explicitly orthogonal to projects.db and AgentMemory on :3111
- Safety checks include backup, dangling-parent cleanup, and AgentMemory liveness verification
- File is 9819 bytes, 210 total lines; output truncated after line 30

## Concepts
- SQLite session store hygiene
- state.db session pruning
- batch session titling
- データベースクリーンアップ

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-session-hygiene/SKILL.md`

_Importance: 3 · Confidence: 1_
