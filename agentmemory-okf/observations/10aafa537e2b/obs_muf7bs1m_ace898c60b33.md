---
type: CommandRun
title: Git commit branch ancestry check
description: Verified commit cab55c2b83 presence across branches
resource: agentmemory://observation/obs_muf7bs1m_ace898c60b33
tags: ["git branch --contains", "git merge-base --is-ancestor", "commit ancestry verification", "commandrun"]
timestamp: 2026-09-24T07:19:39.703982+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Ran git commands to determine which branches contain commit cab55c2b83 and whether it has been merged into main or local. The commit lives on three older/feature branches but has not reached main or local, indicating it is isolated from primary integration branches.

## Facts
- Commit hash: cab55c2b83
- Commit exists on branches: fix/gateway-profile-terminal-cwd, local-old-2026-08-02, main-old-2026-08-02
- Commit is NOT an ancestor of main branch
- Commit is NOT an ancestor of local branch
- Command exit code: 0

## Concepts
- git branch --contains
- git merge-base --is-ancestor
- commit ancestry verification

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
