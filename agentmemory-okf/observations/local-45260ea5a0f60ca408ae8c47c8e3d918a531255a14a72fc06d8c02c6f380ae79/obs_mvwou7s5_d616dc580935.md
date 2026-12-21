---
type: CommandRun
title: Process tree inspection shows Hermes UI TUI node process
description: ps output for PIDs 54903, 75319 and their children
resource: agentmemory://observation/obs_mvwou7s5_d616dc580935
tags: ["process tree inspection", "Hermes UI TUI", "node --expose-gc", "commandrun"]
timestamp: 2026-10-31T17:41:40.703974+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

A process inspection command revealed the running process tree: a zsh shell spawned a python3 process, which in turn spawned the node process running the Hermes UI TUI entry point. This confirms the UI TUI is active under node with garbage collection exposed.

## Facts
- PID 54903 is a zsh shell (PPID 54902, elapsed 16:43)
- PID 75319 is node running /Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js with --expose-gc (PPID 75292, elapsed 04:52)
- PID 75292 is python3 -I -c inline script (PPID 54903, elapsed 04:53), child of zsh
- Process hierarchy: zsh (54903) → python3 (75292) → node UI TUI (75319)

## Concepts
- process tree inspection
- Hermes UI TUI
- node --expose-gc

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`

_Importance: 3 · Confidence: 1_
