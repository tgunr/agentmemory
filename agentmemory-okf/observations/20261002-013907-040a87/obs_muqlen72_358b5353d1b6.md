---
type: discovery
title: View Skill: session-organization
description: Documentation for moving Hermes sessions between profiles
resource: agentmemory://observation/obs_muqlen72_358b5353d1b6
tags: ["SQLite session migration", "FTS5 indexing", "Profile-based organization", "ID collision handling", "Hermes profiles", "discovery"]
timestamp: 2026-10-02T06:39:15.949015+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

I retrieved the definition for the 'session-organization' skill. This skill provides a workflow for discovering sessions via search, classifying them by topic, verifying target profiles, and using Python code to batch-transfer session data between SQLite databases.

## Facts
- The skill facilitates moving Hermes sessions between profiles by topic or project.
- Global/default database is at ~/.hermes/state.db.
- Named profile databases are at ~/.hermes/profiles/<name>/state.db.
- Transfer process requires remapping message IDs to avoid collisions in the target SQLite database.
- FTS5 indexes must be rebuilt after manual SQLite insertions.

## Concepts
- SQLite session migration
- FTS5 indexing
- Profile-based organization
- ID collision handling
- Hermes profiles

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
