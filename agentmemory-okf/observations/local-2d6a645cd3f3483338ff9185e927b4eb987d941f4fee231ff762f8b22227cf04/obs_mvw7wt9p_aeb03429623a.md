---
type: FileRead
title: Read console adapter implementation
description: /warden/adapters/console.py
resource: agentmemory://observation/obs_mvw7wt9p_aeb03429623a
tags: ["JSONL scenario replay", "adapter pattern", "mocking external dependencies", "fileread"]
timestamp: 2026-10-31T09:47:48.392803+00:00
source: agentmemory
session_id: local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee231ff762f8b22227cf04
importance: 3
confidence: 1
---
# Summary

The user examined the console adapter to understand how scenarios are replayed. This file provides a way to test the engine logic using mocked contact and message events in JSONL format.

## Facts
- The console adapter replays JSONL scenario files through the Engine without requiring Telegram.
- Scenario line types include "contact" and "message".
- The load_scenario function parses JSONL, ignoring empty lines and comments starting with "#".
- run_scenario manages a local dictionary of Contact objects based on the scenario stream.

## Concepts
- JSONL scenario replay
- adapter pattern
- mocking external dependencies

## Files
- `/Users/davec/Desktop/telegram-warden/warden/adapters/console.py`

_Importance: 3 · Confidence: 1_
