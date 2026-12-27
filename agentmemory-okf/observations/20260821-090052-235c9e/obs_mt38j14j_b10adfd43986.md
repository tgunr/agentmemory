---
type: CommandRun
title: Grep reveals _SlashWorker class and restart logic in server.py
description: Searching slash_worker references in tui_gateway/server.py
resource: agentmemory://observation/obs_mt38j14j_b10adfd43986
tags: ["slash_worker subprocess management", "_SlashWorker class lifecycle", "session restart logic", "commandrun"]
timestamp: 2026-08-21T17:40:21.230920+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A grep command searched for slash_worker and _SlashWorker references in server.py, revealing the class definition, restart logic, and session management patterns. The _SlashWorker manages child processes for Hermes agent slash commands, with poll()-guarded close for idempotency and explicit restart functions triggered during /compress and post-turn operations.

## Facts
- _SlashWorker class defined at line 404 in /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- _restart_slash_worker function defined at line 4820, creates new _SlashWorker at line 4833
- _SlashWorker.close() is poll()-guarded for idempotency (line 878)
- slash_worker child processes run Hermes agent and need provider credentials (line 426)
- Restart triggered at lines 5075 and 5493 with restart_slash_worker flag

## Concepts
- slash_worker subprocess management
- _SlashWorker class lifecycle
- session restart logic

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
