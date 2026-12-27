---
type: Error
title: Terminal command rejected due to background wrappers
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_mtg5srs0_b6df5df56653
tags: ["background process management", "Hermes terminal tool", "error"]
timestamp: 2026-08-30T18:44:57.117419+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

A terminal command executed under a post_tool_call hook was rejected because it used nohup and shell background (&) wrappers in a foreground context. Hermes requires background processes to be launched using the background=true parameter instead, with readiness checks and tests run in separate commands.

## Facts
- Command attempted: chmod +x scripts, cp memory.db to /tmp backup, nohup watch_and_clean.sh with background &
- Exit code: -1, error: Foreground command uses shell-level background wrappers (nohup/disown/setsid)
- Required fix: re-send as terminal(command="<cmd>", background=true, notify_on_complete=true) without nohup/wrapper
- Paths involved: /Users/davec/.basic-memory/memory.db, /tmp/bm_watcher.log, /Users/davec/.startup/basic-memory

## Concepts
- background process management
- Hermes terminal tool

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/tmp/bm_watcher.log`
- `/Users/davec/.startup/basic-memory`
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`

_Importance: 4 · Confidence: 1_
