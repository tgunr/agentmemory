---
type: Observation
title: Created session-organization skill
description: New autonomous AI agent skill for Hermes session management
resource: agentmemory://observation/obs_mtajc2ip_c33ec11bece0
tags: ["session management", "SQLite migration", "FTS5 indexing", "ID collision handling", "Hermes profiles", "observation"]
timestamp: 2026-08-26T20:17:15.454245+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 7
confidence: 1
---
# Summary

A new skill 'session-organization' was created to allow the agent to manage Hermes sessions across different profiles. It provides a structured workflow for discovering, classifying, and safely migrating session data using SQLite operations and collision-aware ID remapping.

## Facts
- Skill name: session-organization
- Purpose: Move Hermes sessions between profiles by topic or project
- Global DB path: ~/.hermes/state.db
- Profile DB path: ~/.hermes/profiles/<name>/state.db
- Requires FTS5 index rebuild after manual SQLite inserts
- Transfer workflow involves: Discovery (session_search), Classification, Profile Verification, and Batch Transfer via execute_code with ID collision handling

## Concepts
- session management
- SQLite migration
- FTS5 indexing
- ID collision handling
- Hermes profiles

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/session-organization/SKILL.md`

_Importance: 7 · Confidence: 1_
