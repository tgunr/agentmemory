---
type: CommandRun
title: Git tree hash comparison
description: Comparing tree hashes between old and new memory repositories
resource: agentmemory://observation/obs_mxotouwd_bf0621100f1c
tags: ["git tree hash", "git rev-parse", "repository state comparison", "commandrun"]
timestamp: 2026-12-15T14:54:44.077556+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

A shell command was executed to compare the git tree hashes of two different repository states. The comparison confirmed that the filesystem structure has changed between the old check and the new memory state.

## Facts
- Old tree hash (fa43a93b9): 30b5d247beb71f3b6c988671e3df68837321592b
- New tree hash (45d8b4518): cdd4f8971db9b9418a374cbfa843bf3dd0eed447
- The trees are not identical

## Concepts
- git tree hash
- git rev-parse
- repository state comparison

## Files
- `/tmp/am-oldcheck2`
- `/tmp/am-scrub/agentmemory`
- `/tmp/old-tree.txt`
- `/tmp/new-tree.txt`

_Importance: 4 · Confidence: 1_
