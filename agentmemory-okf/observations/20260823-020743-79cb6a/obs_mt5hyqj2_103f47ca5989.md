---
type: FileRead
title: Read update_cmd.py logic
description: Inspecting the git update and rollback mechanism
resource: agentmemory://observation/obs_mt5hyqj2_103f47ca5989
tags: ["git fast-forward merge", "automated rollback", "shallow checkout", "version control safety", "fileread"]
timestamp: 2026-08-23T07:40:02.891226+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

Examined the implementation of the update command in hermes_cli. The code prioritizes safety by attempting fast-forward merges and uses pre-update SHAs for potential rollbacks to prevent bricking the CLI due to bad commits.

## Facts
- The update process captures the pre-pull SHA via _capture_head_sha to allow auto-rollback.
- Uses `git merge --ff-only origin/<branch>` instead of `git pull` to avoid redundant network fetches.
- Includes a safety mechanism to detect if the user is on a custom branch to prevent `reset --hard` from destroying local commits.
- Reference to PR #28452: an incident where merge-conflict markers in config.py bricked the CLI during updates.

## Concepts
- git fast-forward merge
- automated rollback
- shallow checkout
- version control safety

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 5 · Confidence: 1_
