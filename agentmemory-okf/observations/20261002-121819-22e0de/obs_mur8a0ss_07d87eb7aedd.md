---
type: CommandRun
title: grep max_turns and goal settings in Hermes config
description: Searched default and worker profiles for goal-related config values
resource: agentmemory://observation/obs_mur8a0ss_07d87eb7aedd
tags: ["configuration", "goal settings", "max_turns", "commandrun"]
timestamp: 2026-10-02T17:19:31.465486+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 3
confidence: 1
---
# Summary

Ran grep against Hermes config files to locate goal-related settings. Found max_turns defined twice in the default config (60 at line 14, 20 at line 329 within a goals block), along with group sessions, hooks auto-accept, and human delay settings. The worker profile config contained no matching entries.

## Facts
- config.yaml line 14: max_turns: 60
- config.yaml line 329: max_turns: 20
- goals block starts at config.yaml line 328
- goals.max_turns: 20
- goals.group_sessions_per_user: true
- goals.hooks_auto_accept: false
- goals.human_delay.max_ms: 2500
- No matches found in worker profile config (no output for that path)

## Concepts
- configuration
- goal settings
- max_turns

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 3 · Confidence: 1_
