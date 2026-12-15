---
type: CommandRun
title: Inspect file locks using lsof
description: Checking which processes are holding files open
resource: agentmemory://observation/obs_mxolvp6j_fd47016f7e02
tags: ["file locking", "process inspection", "lsof", "git hooks", "commandrun"]
timestamp: 2026-12-15T11:16:06.331417+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 4
confidence: 1
---
# Summary

The user ran lsof on multiple PIDs to identify which processes are accessing specific files in the OpenWarp repository. This was likely done to debug file access conflicts or locks, specifically noting git processes holding open source files.

## Facts
- Command executed: lsof -p [PIDs] to inspect specific process file descriptors
- PID 6668 (git) has a lock on /Users/davec/Desktop/OpenWarp/app/src/search/ai_context_menu/rules/data_source.rs
- Git processes appear to be associated with GitKraken.app
- The investigation targets PIDs 6668, 41612, 40922, and 41405

## Concepts
- file locking
- process inspection
- lsof
- git hooks

## Files
- `/Users/davec/Desktop/OpenWarp/app/src/search/ai_context_menu/rules/data_source.rs`

_Importance: 4 · Confidence: 1_
