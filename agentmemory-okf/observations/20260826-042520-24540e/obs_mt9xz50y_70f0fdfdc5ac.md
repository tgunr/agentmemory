---
type: CommandRun
title: git status check for hermes-webui repository
description: Terminal command run to inspect repo state
resource: agentmemory://observation/obs_mt9xz50y_70f0fdfdc5ac
tags: ["git status", "git branch tracking", "ahead/behind", "commandrun"]
timestamp: 2026-08-26T10:19:20.240325+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 3
confidence: 1
---
# Summary

Ran a git status inspection on the hermes-webui repository to check working tree cleanliness, branch position, and remote tracking state. The working tree is clean, on master branch, which trails origin/master by 305 commits; HEAD is a merge commit from PR #6487.

## Facts
- Repository path: /Users/davec/hermes-webui
- Working tree is clean (git status --short returned empty)
- Current branch: master
- master is behind origin/master by 305 commits
- HEAD commit: 320789ae Merge pull request #6487 from starship-s/fix/interim-anchor-final-character
- Only local branch is master, tracking origin/master
- sed ahead/behind comparison failed due to escaping issue

## Concepts
- git status
- git branch tracking
- ahead/behind

## Files
- `/Users/davec/hermes-webui`

_Importance: 3 · Confidence: 1_
