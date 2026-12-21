---
type: CommandRun
title: Git rebase --skip failed on promisor remote commit fetch
description: Rebase progressed 68/200 to 95/200 before fatal error
resource: agentmemory://observation/obs_mv2m24mt_fd4f3a31434d
tags: ["git rebase", "promisor remote", "partial clone", "commandrun"]
timestamp: 2026-10-10T16:30:45.745941+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 5
confidence: 1
---
# Summary

A git rebase --skip was executed to continue an interactive rebase of 200 commits. It progressed through commits 68 to 95 before failing because a promisor remote could not provide the required commit object, causing the rebase to abort with exit code 128.

## Facts
- Command executed: git rebase --skip; echo "EXIT=$?" with 600s timeout
- Rebase advanced from 68/200 to 95/200 commits before failing
- Fatal error: remote error: upload-pack: not our ref d2b028027ad59544c9cda850eead92250cbf34be
- Could not fetch commit 3ac5cdd843760aae9d91a58bf7812ee3dae45615 from promisor remote
- Shell reported EXIT=128; tool exit_code was 0 because echo was the last command

## Concepts
- git rebase
- promisor remote
- partial clone

## Files
- `.git`

_Importance: 5 · Confidence: 1_
