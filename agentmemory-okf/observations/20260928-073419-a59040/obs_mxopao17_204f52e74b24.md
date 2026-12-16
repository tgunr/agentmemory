---
type: Error
title: Git command failed: invalid object name
description: Attempted to inspect git tree and object presence
resource: agentmemory://observation/obs_mxopao17_204f52e74b24
tags: ["git object lookup", "git ls-tree", "git error 128", "error"]
timestamp: 2026-12-15T12:51:43.531629+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The terminal command failed because the specified git commit hash (90ffdf6) does not exist in the local repository. This prevented the agent from verifying the presence of specific files or the commit itself.

## Facts
- Command attempted to list files in git tree for commit 90ffdf6
- Command attempted to verify existence of commit 90ffdf6 using git cat-file
- Exit code 128 returned
- Error message: "fatal: Not a valid object name 90ffdf6"

## Concepts
- git object lookup
- git ls-tree
- git error 128

## Files
- `~/.hermes/_retired/ai-20261214_003945/workspace/agentmemory`

_Importance: 4 · Confidence: 1_
