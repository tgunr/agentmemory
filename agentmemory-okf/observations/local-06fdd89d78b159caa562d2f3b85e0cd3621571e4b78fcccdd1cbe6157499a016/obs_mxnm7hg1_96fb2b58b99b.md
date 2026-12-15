---
type: Error
title: Terminal command timeout
description: git log and grep search for PassiveColdError
resource: agentmemory://observation/obs_mxnm7hg1_96fb2b58b99b
tags: ["git log search", "grep", "command timeout", "PassiveColdError", "error"]
timestamp: 2026-12-14T18:37:30.001077+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 3
confidence: 1
---
# Summary

A complex terminal command combining git history searches and grep was executed to trace "PassiveColdError". The command exceeded the 120s timeout limit before producing output.

## Facts
- Command attempted to search for "PassiveColdError" or "isPassiveColdError" in apps/desktop/electron and apps/desktop
- The command included git log, git branch, and grep
- Execution timed out after 120 seconds (exit code 124)

## Concepts
- git log search
- grep
- command timeout
- PassiveColdError

## Files
- `apps/desktop/electron`
- `apps/desktop`

_Importance: 3 · Confidence: 1_
