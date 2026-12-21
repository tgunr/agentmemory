---
type: CommandRun
title: Git status check on classify SKILL.md and deployed copy
description: Verified whether the classify skill edit is tracked and whether the deployed copy is versioned
resource: agentmemory://observation/obs_muqo4thc_c6a1db4eb1cb
tags: ["git status", "rollback path", "backup file naming", "deployed copy not versioned", "commandrun"]
timestamp: 2026-10-02T07:55:36.382848+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A check confirmed the classify skill edit lives in the knowledge repo as a tracked modification, with a pre-pin backup file alongside it. The deployed copy is not git-tracked, meaning rollback must rely on other mechanisms (e.g. the .bak-prepin backup) rather than git.

## Facts
- In knowledge repo /Volumes/alpha/sources/hermes-knowledge, `skills/autonomous-ai-agents/classify/SKILL.md` shows as modified (`M`) in git status.
- An untracked backup file `skills/autonomous-ai-agents/classify/SKILL.md.bak-prepin` exists in the classify directory.
- The deployed copy path $H is not a git repository: `git rev-parse --is-inside-work-tree` returned `fatal: not a git repository`, so git is not a rollback path for the deployed copy.

## Concepts
- git status
- rollback path
- backup file naming
- deployed copy not versioned

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md.bak-prepin`

_Importance: 5 · Confidence: 1_
