---
type: CommandRun
title: Git ancestor check on two commits against two branches
description: Repository /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mudvam8j_13ef005f8a5d
tags: ["git merge-base --is-ancestor", "commit ancestry verification", "branch state comparison", "commandrun"]
timestamp: 2026-09-23T08:55:03.953355+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran a git merge-base --is-ancestor check for commits 4aeeebfc8 and ec27d06d7 against branches local and up/main. Both commits are ancestors of the local branch but not of up/main, indicating the local branch contains these commits while up/main does not.

## Facts
- Commit 4aeeebfc8 is an ancestor of local=YES and up/main=no
- Commit ec27d06d7 is an ancestor of local=YES and up/main=no
- Command exit code was 0 with no error

## Concepts
- git merge-base --is-ancestor
- commit ancestry verification
- branch state comparison

## Files
- `/Users/davec/Work/openwarp`

_Importance: 5 · Confidence: 1_
