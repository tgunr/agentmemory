---
type: Error
title: Memory write rejected — over 4,096 char limit
description: hermes-agent repo entry replace operation failed (4,198/4,096)
resource: agentmemory://observation/obs_muf8ylmp_4ebcd2bfdebc
tags: ["memory compression", "size limit", "git worktree", "hermes-agent", "error"]
timestamp: 2026-09-24T08:05:24.094387+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A memory replace operation for the hermes-agent repository entry was rejected because it would exceed the 4,096 character memory limit. The batch failed entirely with no changes applied. The entry described git worktree configuration, branch tracking details, and superseded shell commands.

## Facts
- Memory replace operation targeted the ~/.hermes/hermes-agent entry
- Operation would push memory to 4,198/4,096 chars, exceeding the 4,096 limit
- Current memory usage was 4,008/4,096 chars before the attempt
- Batch is all-or-nothing, so no changes were applied
- Entry describes git worktree at ~/.hermes/hermes-agent tracking tg/main (NOT origin/main)

## Concepts
- memory compression
- size limit
- git worktree
- hermes-agent

## Files
- `~/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
