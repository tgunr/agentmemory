---
type: file_write
title: Create Git index repair script
description: Script to resolve stale index.lock and verify GitKraken git replica
resource: agentmemory://observation/obs_mxomk2fk_5b2e3c4aa62f
tags: ["git index lock", "git update-index", "git porcelain v2", "git status replication", "stale lock file removal", "file_write"]
timestamp: 2026-12-15T11:35:03.248980+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 5
confidence: 1
---
# Summary

A Python script was written to debug and fix Git index issues. It attempts to clear stale lock files and verify if the packaged Git binary used by GitKraken behaves identically to the system Git after an index refresh.

## Facts
- Target repository: /Users/davec/Desktop/OpenWarp
- Script removes stale .git/index.lock after checking for active processes via lsof and ps
- Uses system git (homebrew) to run 'update-index --refresh'
- Replicates GitKraken's git environment by using its packaged git binary and specific config flags
- Config flags include: core.fsmonitor=false, credential.helper=, submodule.recurse=false, and custom hooksPath

## Concepts
- git index lock
- git update-index
- git porcelain v2
- git status replication
- stale lock file removal

## Files
- `/Users/davec/.hermes/profiles/free/cache/scratch/refresh_index_verify.py`

_Importance: 5 · Confidence: 1_
