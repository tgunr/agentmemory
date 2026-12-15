---
type: CommandRun
title: Inspect GitKraken logs and spawn failures
description: Analyzing diagnostic logs in ~/.gitkraken/logs
resource: agentmemory://observation/obs_mxolv2q0_fb32292c92ac
tags: ["spawn failure", "ENOENT", "GitKraken logs", "process spawning", "commandrun"]
timestamp: 2026-12-15T11:15:37.224448+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 5
confidence: 1
---
# Summary

The user executed a command to list recent GitKraken log directories and inspect the contents of the most recent diagnostic spawn-failure files. The logs reveal a recurring ENOENT error, suggesting the GitKraken application is unable to locate its internal git binary at the expected path.

## Facts
- Multiple spawn-failure logs found in ~/.gitkraken/logs/diagnostics/
- Errors consistently report ENOENT when attempting to spawn /Applications/GitKraken.app/Contents/Resources/app.asar.unpacked/git/bin/git
- Failure pattern includes 'worktree failed', 'cat-file failed', and 'status failed'
- The error code errno=-2 indicates a file or directory not found for the git binary

## Concepts
- spawn failure
- ENOENT
- GitKraken logs
- process spawning

## Files
- `~/.gitkraken/logs/diagnostics/spawn-failures-2026-11-25.txt`
- `~/.gitkraken/logs/diagnostics/spawn-failures-2026-11-21.txt`
- `~/.gitkraken/logs/diagnostics/spawn-failures-2026-11-10.txt`
- `~/.gitkraken/logs/diagnostics/spawn-failures-2026-11-09.txt`
- `~/.gitkraken/logs/diagnostics/spawn-failures-2026-08-01.txt`

_Importance: 5 · Confidence: 1_
