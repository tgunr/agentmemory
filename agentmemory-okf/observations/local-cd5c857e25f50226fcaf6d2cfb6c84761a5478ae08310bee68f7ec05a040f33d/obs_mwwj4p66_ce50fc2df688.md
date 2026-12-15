---
type: Error
title: Terminal command timed out
description: Git search and log investigation failed due to timeout
resource: agentmemory://observation/obs_mwwj4p66_ce50fc2df688
tags: ["git log search", "command timeout", "git worktree", "error"]
timestamp: 2026-11-25T19:41:34.446935+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

An attempt to perform deep git history analysis and string searching via terminal timed out after 90 seconds. The complexity of searching across all branches and the git directory likely exceeded the default timeout threshold.

## Facts
- Command attempted to run multiple git operations including log searches for 'hierarchy' and specific commit hashes.
- The command hit the 90s timeout limit (exit code 124).
- The working directory was /Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project

## Concepts
- git log search
- command timeout
- git worktree

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project`

_Importance: 3 · Confidence: 1_
