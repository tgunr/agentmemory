---
type: Error
title: Skill creation failed: description too long
description: Skill management error during 'session-organization' creation
resource: agentmemory://observation/obs_mtajacgo_8b3e3d93fe29
tags: ["skill management", "metadata constraints", "session organization", "SQLite profile migration", "error"]
timestamp: 2026-08-26T20:15:55.029200+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 5
confidence: 1
---
# Summary

Attempted to create a new skill for organizing Hermes sessions across profiles. The operation failed because the description was too verbose for the system's indexing requirements.

## Facts
- Action 'create' for skill 'session-organization' failed.
- The description field was 293 characters, exceeding the 60-character system-prompt budget.
- Long descriptions cause the skill index to truncate, destroying routing signals.
- Required format: one sentence, trigger first, ends with a period.

## Concepts
- skill management
- metadata constraints
- session organization
- SQLite profile migration

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
