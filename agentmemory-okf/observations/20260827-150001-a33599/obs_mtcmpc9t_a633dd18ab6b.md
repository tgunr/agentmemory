---
type: FileRead
title: Read session transfer skill documentation
description: Examining SKILL.md for session transfer logic and integration instructions
resource: agentmemory://observation/obs_mtcmpc9t_a633dd18ab6b
tags: ["SQLite session transfer", "Quick-command configuration", "Argument expansion ($@ vs $1)", "Profile-based database storage", "fileread"]
timestamp: 2026-08-28T07:27:05.820704+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

The agent read the documentation for the session transfer skill to understand how to use the `transfer_session.py` script and how to properly configure the slash command in Hermes config. This includes critical details about argument expansion in quick commands and verification methods using sqlite3.

## Facts
- The `transfer_session.py` script handles moving sessions between SQLite databases located in ~/.hermes/profiles/{profile}/state.db
- The script uses `Path.home() / ".hermes"` as the base directory
- Quick-command configuration for session-transfer must use `"$@"` instead of `$1 $2 $3` because the dispatcher only expands `$1` and `$@`
- The script aborts if a session ID collision occurs in the target database to prevent duplication

## Concepts
- SQLite session transfer
- Quick-command configuration
- Argument expansion ($@ vs $1)
- Profile-based database storage

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
