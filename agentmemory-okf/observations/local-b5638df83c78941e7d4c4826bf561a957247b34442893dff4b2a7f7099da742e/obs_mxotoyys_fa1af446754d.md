---
type: CommandRun
title: Execute cross-repo git diff
description: Comparing changes between am-oldcheck2 and am-scrub/agentmemory
resource: agentmemory://observation/obs_mxotoyys_fa1af446754d
tags: ["git diff", "cross-repo diff", "git fatal bad object", "commandrun"]
timestamp: 2026-12-15T14:54:49.348589+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

The agent attempted to run a multi-step shell command to compare git statistics across two different repositories. The operation failed because the git object referenced in the second part of the command is missing or corrupt.

## Facts
- Command attempted to diff git stats between commits fa43a93b9 and 45d8b4518 in /tmp/am-oldcheck2
- Command attempted a cross-repo diff using tree files in /tmp/am-scrub/agentmemory
- Git error: fatal: bad object 30b5d247beb71f3b6c988671e3df68837321592b

## Concepts
- git diff
- cross-repo diff
- git fatal bad object

## Files
- `/tmp/am-oldcheck2`
- `/tmp/am-scrub/agentmemory`
- `/tmp/old-tree.txt`
- `/tmp/new-tree.txt`

_Importance: 4 · Confidence: 1_
