---
type: Error
title: Git branch creation failed
description: Command attempt to create backup branch and rebase
resource: agentmemory://observation/obs_mxm3pjs2_c46dd5103d11
tags: ["git rebase", "git branch conflict", "git error 128", "error"]
timestamp: 2026-12-13T17:11:53.954813+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 4
confidence: 1
---
# Summary

The attempt to create a timestamped backup branch before performing a rebase failed because the target branch name already exists in the local repository. This prevents the subsequent rebase command from executing.

## Facts
- Command: git branch backup/pre-1.0.3-$(date +%Y%m%d) main && git rebase v1.0.3
- Error: fatal: a branch named 'backup/pre-1.0.3-20261213' already exists
- Exit code: 128

## Concepts
- git rebase
- git branch conflict
- git error 128

_Importance: 4 · Confidence: 1_
