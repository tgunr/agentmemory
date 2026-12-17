---
type: discovery
title: Skill View: hermes-session-recovery
description: Documentation for diagnosing and recovering missing Hermes sessions
resource: agentmemory://observation/obs_mto6q0dz_6e8aadfe4ec6
tags: ["session recovery", "SQLite troubleshooting", "multi-profile management", "hermes session recovery", "discovery"]
timestamp: 2026-09-05T09:32:57.333470+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'hermes-session-recovery' skill documentation. This skill provides a structured workflow for troubleshooting lost session history in the Hermes ecosystem, emphasizing direct SQLite inspection over UI-based debugging.

## Facts
- Missing sessions are often still present in SQLite `state.db` but not visible in the Desktop UI.
- Session stores are located at `~/.hermes/state.db` and `~/.hermes/profiles/<name>/state.db`.
- Recovery involves auditing multiple `state.db` locations, checking backups (`.bak.*`), and verifying JSON dumps.
- CLI tools (`hermes sessions list`, `hermes --resume`) can bypass UI issues by reading SQLite directly.
- A Python diagnostic script is provided to audit session counts and timestamps across all profile stores.

## Concepts
- session recovery
- SQLite troubleshooting
- multi-profile management
- hermes session recovery

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/`

_Importance: 5 · Confidence: 1_
