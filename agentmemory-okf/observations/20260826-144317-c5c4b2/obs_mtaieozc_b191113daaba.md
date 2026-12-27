---
type: CommandRun
title: Inspected Hermes profile directory structure
description: Python script scanned ~/.hermes/profiles and hermes_constants.py references
resource: agentmemory://observation/obs_mtaieozc_b191113daaba
tags: ["Hermes profile directory structure", "active_profile file resolution", "get_hermes_home", "commandrun"]
timestamp: 2026-08-26T19:51:18.261613+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 4
confidence: 1
---
# Summary

A Python script enumerated profile directories under ~/.hermes/profiles to understand the Hermes runtime layout. All 9 profiles have skills directories, and a global skills dir exists. The runtime determines the active profile via an active_profile file rather than environment variables, which are both unset.

## Facts
- 9 profile directories exist under /Users/davec/.hermes/profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All profile directories have a skills subdirectory (skills_dir exists=True)
- Global skills directory /Users/davec/.hermes/skills exists
- Environment variables HERMES_PROFILE and HERMES_HOME are both unset (None)
- hermes_constants.py defines get_hermes_home() and uses active_profile file to determine active profile

## Concepts
- Hermes profile directory structure
- active_profile file resolution
- get_hermes_home

## Files
- `/Users/davec/.hermes/profiles`
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`
- `/Users/davec/.hermes/skills`

_Importance: 4 · Confidence: 1_
