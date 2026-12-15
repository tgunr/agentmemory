---
type: discovery
title: System Status and Session Inspection
description: Checking Hermes runtime, kilo usage, and active SQLite sessions
resource: agentmemory://observation/obs_mxnn5nba_efb242fd31b6
tags: ["runtime session management", "SQLite state monitoring", "token usage tracking", "Hermes runtime", "discovery"]
timestamp: 2026-12-14T19:04:03.910733+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The user inspected the local Hermes environment by querying usage status, active sessions, and the internal SQLite state database. This provides visibility into model usage, billing providers, and token consumption across recent sessions.

## Facts
- Current active session is using model 'subquadratic/subq-savant-1.4' via 'custom:kilocode' provider.
- The system state is managed via a SQLite database at ~/.hermes/state.db.
- Active session ID: agent:main:local:dm:local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d.
- Recent session usage includes various models like kilo-auto/free and kilo-auto/frontier.

## Concepts
- runtime session management
- SQLite state monitoring
- token usage tracking
- Hermes runtime

## Files
- `~/.hermes/scripts/kilo_usage_status.json`
- `~/.hermes/runtime/active_sessions.json`
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
