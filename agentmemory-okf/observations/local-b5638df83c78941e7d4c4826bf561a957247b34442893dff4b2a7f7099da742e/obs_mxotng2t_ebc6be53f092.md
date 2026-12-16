---
type: CommandRun
title: Git history revision comparison
description: Comparing commit counts between old and new git states
resource: agentmemory://observation/obs_mxotng2t_ebc6be53f092
tags: ["git history comparison", "git rev-list", "shell scripting", "commandrun"]
timestamp: 2026-12-15T14:53:38.213667+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

The user executed a complex shell pipeline to compare the git commit history of the current 'agentmemory' repository against a backup. The comparison shows that the new repository has 556 commits that were not present in the previous state.

## Facts
- Old repository state had 0 commits recorded in the comparison test.
- New repository state (agentmemory) has 556 commits.
- The command used `git rev-list --all` to extract commit histories.
- The script compared the sets of revisions using `comm -23`.

## Concepts
- git history comparison
- git rev-list
- shell scripting

## Files
- `/tmp/new-revs.txt`
- `/tmp/old-revs.txt`
- `agentmemory`

_Importance: 4 · Confidence: 1_
