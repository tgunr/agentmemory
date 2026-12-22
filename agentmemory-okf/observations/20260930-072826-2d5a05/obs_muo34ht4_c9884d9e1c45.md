---
type: CommandRun
title: Git metadata files unreadable due to resource deadlock
description: cat on /Users/davec/Desktop/DXF/.git/logs/HEAD, .git/kilo, .git/gk/config all failed
resource: agentmemory://observation/obs_muo34ht4_c9884d9e1c45
tags: ["file system deadlock", "macOS EDEADLK", "Git internals", "commandrun"]
timestamp: 2026-09-30T12:31:56.965430+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 4
confidence: 1
---
# Summary

A terminal command tried to display the contents of three Git-related files (.git/logs/HEAD, .git/kilo, .git/gk/config) inside the DXF repository. Every read failed with "Resource deadlock avoided", suggesting an OS-level file lock (EDEADLK) on macOS is blocking access to these paths. The command exited with code 1 and produced no useful file content.

## Facts
- Command attempted to read three files under /Users/davec/Desktop/DXF/.git/
- All three reads returned "Resource deadlock avoided" error
- Exit code was 1, indicating command failure
- Affected files: .git/logs/HEAD, .git/kilo, .git/gk/config

## Concepts
- file system deadlock
- macOS EDEADLK
- Git internals

## Files
- `/Users/davec/Desktop/DXF/.git/logs/HEAD`
- `/Users/davec/Desktop/DXF/.git/kilo`
- `/Users/davec/Desktop/DXF/.git/gk/config`

_Importance: 4 · Confidence: 1_
