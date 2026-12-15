---
type: CommandRun
title: Database integrity check and profile retirement
description: Cleaning up Hermes user profiles and verifying SQLite state
resource: agentmemory://observation/obs_mxmwkgf4_155df7f08372
tags: ["SQLite integrity check", "profile management", "data archiving", "commandrun"]
timestamp: 2026-12-14T06:39:45.184020+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent performed a maintenance routine on the Hermes environment. It verified the integrity of the local SQLite state database and archived specific user profiles (cc, ai, designer) to a retirement directory to clean up the active profiles list.

## Facts
- SQLite integrity check for $HOME/.hermes/state.db returned 'ok'
- Database contains 1,328 sessions and 132,489 messages
- Profiles 'cc', 'ai', and 'designer' were moved to $HOME/.hermes/_retired/ with timestamped suffixes
- Remaining active profiles: default, ollama, systems, and worker

## Concepts
- SQLite integrity check
- profile management
- data archiving

## Files
- `$HOME/.hermes/state.db`
- `$HOME/.hermes/profiles/`
- `$HOME/.hermes/_retired/`

_Importance: 5 · Confidence: 1_
