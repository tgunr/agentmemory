---
type: file_write
title: session-transfer skill patched with session migration script
description: skill_manage action=patch mode=replace name=session-transfer
resource: agentmemory://observation/obs_mtbzuesc_d784093a61f3
tags: ["session transfer", "Hermes profiles", "SQLite database migration", "file_write"]
timestamp: 2026-08-27T20:47:11.144721+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

The session-transfer skill was updated with a Python script that migrates a Hermes session and its messages from a source profile to a target profile. It resolves the active session when "this" is specified, remaps message IDs to avoid collisions, copies session metadata, and optionally verifies row counts after transfer.

## Facts
- Skill "session-transfer" was replaced via skill_manage with action=patch, mode=replace
- New content is a Python script (transfer_session.py) for moving sessions between Hermes profiles
- Script supports transferring by explicit session ID or "this" for the active (un-ended) session
- Source profile defaults to active profile detected from HERMES_PROFILE_NAME/HERMES_PROFILE env or hermes_cli.profiles
- Target profile database path resolved under ~/.hermes/profiles/<profile>/state.db or ~/.hermes/state.db for default
- Message IDs are remapped using max ID offset; session metadata (project, started_at, ended_at, etc.) is copied to target
- Observation content was truncated mid-script; full transfer logic not fully visible

## Concepts
- session transfer
- Hermes profiles
- SQLite database migration

## Files
- `skill:session-transfer`

_Importance: 5 · Confidence: 1_
