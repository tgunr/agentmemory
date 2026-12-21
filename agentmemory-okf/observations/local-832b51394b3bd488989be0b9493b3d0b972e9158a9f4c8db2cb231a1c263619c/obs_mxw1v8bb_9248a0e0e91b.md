---
type: CommandRun
title: Listed Hermes AI profile directories
description: Terminal command listing /home/davec/.hermes/profiles/free/ and parent profiles directory
resource: agentmemory://observation/obs_mxw1v8bb_9248a0e0e91b
tags: ["terminal command execution", "Hermes AI profiles", "directory listing", "Linux filesystem", "commandrun"]
timestamp: 2026-12-20T16:18:01.559761+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of the Hermes free profile directory and the parent profiles directory. The free profile holds application state, configuration, caches, databases, and user data. The profiles directory shows four available profiles: ctc, default, free, and systems.

## Facts
- Command: ls /home/davec/.hermes/profiles/free/ 2>/dev/null; echo "---"; ls /home/davec/.hermes/profiles/ 2>/dev/null
- Exit code: 0, duration: 102ms, status: ok
- free profile contains: assets, attachments, auth.json, config.yaml, profiles.db, state.db, cache, logs, plugins, sessions, vault, workspace, and many other directories and files
- Parent profiles directory contains four profiles: ctc, default, free, systems

## Concepts
- terminal command execution
- Hermes AI profiles
- directory listing
- Linux filesystem

## Files
- `/home/davec/.hermes/profiles/free/`
- `/home/davec/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
