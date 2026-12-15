---
type: file_write
title: Create session-move.py utility
description: Tool to migrate Hermes sessions between profiles
resource: agentmemory://observation/obs_mtaiggvq_d7b091fd1a66
tags: ["session migration", "SQLite database manipulation", "Hermes profile management", "Python CLI utility", "file_write"]
timestamp: 2026-08-26T19:52:41.076615+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

A new Python utility was created to facilitate the transfer of session data between different Hermes profiles. This is useful for consolidating work or moving sessions when switching development environments.

## Facts
- Script allows moving or copying sessions between Hermes profiles using session IDs.
- Supports a "this" keyword to resolve the current active profile via HERMES_HOME or active_profile file.
- Interacts with SQLite databases (state.db and projects.db) within the .hermes directory structure.
- Includes project verification logic to ensure session CWD matches registered project folders.

## Concepts
- session migration
- SQLite database manipulation
- Hermes profile management
- Python CLI utility

## Files
- `/Users/davec/.hermes/shared-skills/session-move/session-move.py`

_Importance: 5 · Confidence: 1_
