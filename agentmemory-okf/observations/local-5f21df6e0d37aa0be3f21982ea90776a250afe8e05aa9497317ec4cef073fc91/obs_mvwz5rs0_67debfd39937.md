---
type: Error
title: Terminal command timeout
description: Attempted to inspect git stashes and worktree status
resource: agentmemory://observation/obs_mvwz5rs0_67debfd39937
tags: ["git stash", "git status", "command timeout", "error"]
timestamp: 2026-10-31T22:30:35.998008+00:00
source: agentmemory
session_id: local-5f21df6e0d37aa0be3f21982ea90776a250afe8e05aa9497317ec4cef073fc91
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to diagnose the state of the git repository and stashes within the hermes-agent directory. The execution exceeded the maximum allowed time limit, resulting in a timeout error.

## Facts
- Command attempted to list git stashes and check refs in ~/.hermes/hermes-agent
- Command timed out after 420.0 seconds

## Concepts
- git stash
- git status
- command timeout

## Files
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 0.9_
