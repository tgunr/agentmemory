---
type: CommandRun
title: Full screen capture saved via terminal
description: Ran screencapture and listed the resulting PNG file
resource: agentmemory://observation/obs_mxxrte4n_b705af564dd2
tags: ["terminal command", "screenshot capture", "commandrun"]
timestamp: 2026-12-21T21:12:11.975064+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 2
confidence: 1
---
# Summary

A terminal command captured a full-screen screenshot to ss_full.png in the scratch cache directory and listed the file, confirming successful creation with a size of 3,634,688 bytes. The command completed without errors in 1.3 seconds.

## Facts
- Command: cd /Users/davec/.hermes/profiles/develop/cache/scratch && screencapture -x ss_full.png 2>&1; ls -la ss_full.png 2>&1
- Exit code: 0, status: ok, duration: 1302 ms
- Output file: -rw-r--r--@ 1 davec staff 3634688 Dec 21 15:12 ss_full.png
- Working directory: /Users/davec/.hermes/profiles/develop/cache/scratch

## Concepts
- terminal command
- screenshot capture

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/ss_full.png`

_Importance: 2 · Confidence: 1_
