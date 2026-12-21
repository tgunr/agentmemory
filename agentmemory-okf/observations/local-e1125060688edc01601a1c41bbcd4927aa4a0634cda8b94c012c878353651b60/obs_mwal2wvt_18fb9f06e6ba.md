---
type: CommandRun
title: Listed git backup bundle refs; rev-parse --short failed
description: Inspecting /tmp/factorwork-backup-20261110.bundle against local repo refs
resource: agentmemory://observation/obs_mwal2wvt_18fb9f06e6ba
tags: ["git bundle", "git rev-parse", "git refs and remotes", "backup verification", "git stash ref", "commandrun"]
timestamp: 2026-11-10T11:05:14.484105+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 4
confidence: 1
---
# Summary

The agent inspected a git bundle backup of FactorWork to verify its contents; list-heads showed master, mbp, origin/*, stash, and HEAD refs successfully. A follow-up command using `git rev-parse --short` with three refs failed because that option accepts only one revision, so local HEAD/master/origin/master short hashes were not obtained. The backup appears complete but the local-vs-bundle comparison is still pending.

## Facts
- Repo path: /Volumes/alpha/sources/FactorWork
- Bundle path: /tmp/factorwork-backup-20261110.bundle
- `git bundle list-heads` succeeded and reported: master b677a472a9490b8d3cf431b5bac9b4ee3e1a0253, mbp b06851ab0ceb7e1e7f3cc2002e00ff252c122b05
- Bundle also contains: refs/remotes/origin/HEAD 3c1dd7f16fb0ca06235a57a0c6d885d8f14f33b5, refs/remotes/origin/master 3c1dd7f16fb0ca06235a57a0c6d885d8f14f33b5, refs/remotes/origin/mbp b06851ab0ceb7e1e7f3cc2002e00ff252c122b05
- Bundle contains refs/stash eeab8a30accac6af019a8627853feedaacea8872 and HEAD b677a472a9490b8d3cf431b5bac9b4ee3e1a0253
- Second command `git rev-parse --short HEAD master origin/master` failed with exit code 128 and message "fatal: Needed a single revision"
- Cause: --short in rev-parse only accepts a single revision argument, so multiple refs must be resolved in separate calls
- Bundle master (b677a472) differs from bundle origin/master (3c1dd7f1); bundle master matches bundle HEAD

## Concepts
- git bundle
- git rev-parse
- git refs and remotes
- backup verification
- git stash ref

## Files
- `/tmp/factorwork-backup-20261110.bundle`
- `/Volumes/alpha/sources/FactorWork`

_Importance: 4 · Confidence: 1_
