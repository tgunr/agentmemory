---
type: FileRead
title: macOS memory optimization skill documentation read
description: Read SKILL.md for quitting idle GUI apps over SSH to free RAM
resource: agentmemory://observation/obs_mta5y8a8_d0ce7a354989
tags: ["macOS memory optimization", "osascript GUI process management", "launchctl gateway block", "pkill -f SSH session kill pitfall", "vm_stat page count parsing", "fileread"]
timestamp: 2026-08-26T14:02:34.731834+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 6
confidence: 1
---
# Summary

Read the macOS memory optimization skill document which documents a validated technique for reclaiming RAM on a Mac backend by quitting idle GUI apps via osascript over SSH. The document contains two critical pitfalls: launchctl commands are blocked by the Hermes gateway guard, and pkill -f in a loop can kill the SSH session itself. Also notes a vm_stat parsing gotcha with trailing dots breaking arithmetic.

## Facts
- Path: /Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md
- Core technique uses osascript to list GUI processes over SSH, gracefully quit unprotected apps (protecting Hermes, Finder, iTerm2), then escalate to kill by PID after ~8s if needed
- vm_stat parsing gotcha: free/inactive/purge page counts carry a trailing dot (e.g. 525030.) that breaks bash arithmetic; must strip with ${var%.*}
- CRITICAL PITFALL: launchctl bootout/unload/load/bootstrap is refused by the Hermes gateway static content guard even in dead code branches; cannot stop/start macOS launchd services like Ollama from a Hermes slash command
- CRITICAL PITFALL: pkill -f in a loop matches the pattern against the shell's own command line, killing the SSH session and itself; safe alternatives are pgrep -x or killing by explicit PID list captured outside the loop
- Ollama GUI server runs under launchd job net.polymicro.ollama with KeepAlive=true; freeing its RAM requires launchctl which is blocked, so user must do it from an interactive terminal on the Mac
- Never target ai.hermes.* or hermes launchd jobs — filter labels containing hermes out of any job list

## Concepts
- macOS memory optimization
- osascript GUI process management
- launchctl gateway block
- pkill -f SSH session kill pitfall
- vm_stat page count parsing

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md`

_Importance: 6 · Confidence: 1_
