---
type: CommandRun
title: Profile management and database integrity check
description: Retiring empty ollama profile and auditing system state
resource: agentmemory://observation/obs_mxmwlefa_32d397f4c338
tags: ["profile management", "sqlite integrity check", "database maintenance", "commandrun"]
timestamp: 2026-12-14T06:40:29.254975+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The user executed a maintenance script to retire an empty 'ollama' profile and verify the health of the Hermes system state. The database is intact, and the profile rotation was successful.

## Facts
- The 'ollama' profile directory was moved to ~/.hermes/_retired/ollama-skeleton-[timestamp] because it contained no sessions.
- Current profiles available: ai, cc, default, designer, systems.
- Main database state: 1328 sessions and 132499 messages.
- SQLite integrity check for $HOME/.hermes/state.db returned 'ok'.

## Concepts
- profile management
- sqlite integrity check
- database maintenance

## Files
- `~/.hermes/profiles/ollama`
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
