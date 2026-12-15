---
type: CommandRun
title: Cleanup empty Hermes profiles
description: Archiving empty worker profiles to _retired directory
resource: agentmemory://observation/obs_mxmwkwwd_68e0ce08fb1d
tags: ["profile management", "data archival", "sqlite3 state management", "shell scripting", "commandrun"]
timestamp: 2026-12-14T06:40:06.541510+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The user executed a shell script to identify and archive empty Hermes worker profiles. This prevents cluttered profile directories by moving skeletons that contain no session data to a retired storage location.

## Facts
- Identified empty profile skeletons for 'ollama' and 'worker'
- Empty profiles are defined as having 0 sessions in state.db or being otherwise empty
- Moved empty profiles to $HOME/.hermes/_retired/ with a timestamp suffix
- Total size of retired profiles is 3.2G

## Concepts
- profile management
- data archival
- sqlite3 state management
- shell scripting

## Files
- `/Users/davec/.hermes/profiles/`
- `/Users/davec/.hermes/_retired/`

_Importance: 4 · Confidence: 1_
