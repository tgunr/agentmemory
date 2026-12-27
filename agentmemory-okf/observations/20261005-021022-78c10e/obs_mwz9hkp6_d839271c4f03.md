---
type: CommandRun
title: Git commit-tree failed due to git log ref deadlock
description: Terminal command in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9hkp6_d839271c4f03
tags: ["git plumbing commands", "git update-ref", "git refs deadlock", "commit-tree", "commandrun"]
timestamp: 2026-11-27T17:34:57.546040+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to create a git commit using plumbing commands in /Users/davec/Desktop/DXF/imgtagplus. The operation failed with exit code 128 because Git could not append to '.git/logs/refs/heads/main' due to a resource deadlock, so the commit object may exist but the branch reference was not updated.

## Facts
- Command attempted to create a git commit via git write-tree, git commit-tree, and git update-ref refs/heads/main
- Failed with exit code 128: unable to append to '.git/logs/refs/heads/main': Resource deadlock avoided
- Working directory: /Users/davec/Desktop/DXF/imgtagplus
- Command also removed .git/COMMIT_EDITMSG and .git/index.lock before running
- Commit message describes taxonomy autocomplete quick-chips + batch selection feature
- Task ID: 20261005_021022_78c10e, duration 264ms

## Concepts
- git plumbing commands
- git update-ref
- git refs deadlock
- commit-tree

## Files
- `.git/logs/refs/heads/main`
- `.git/COMMIT_EDITMSG`
- `.git/index.lock`

_Importance: 5 · Confidence: 1_
