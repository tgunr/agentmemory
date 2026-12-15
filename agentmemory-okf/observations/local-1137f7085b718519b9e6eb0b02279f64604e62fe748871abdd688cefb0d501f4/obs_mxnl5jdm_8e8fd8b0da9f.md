---
type: CommandRun
title: Analyze branch divergence and ancestry
description: Git status and relationship check between v1.0.4 and origin/main
resource: agentmemory://observation/obs_mxnl5jdm_8e8fd8b0da9f
tags: ["git branch divergence", "git merge-base", "git ancestor check", "git refname ambiguity", "commandrun"]
timestamp: 2026-12-14T18:07:59.578881+00:00
source: agentmemory
session_id: local-1137f7085b718519b9e6eb0b02279f64604e62fe748871abdd688cefb0d501f4
importance: 5
confidence: 1
---
# Summary

Executed a complex git command sequence to determine the relationship between the local v1.0.4 branch and the remote main branch. The results show extreme divergence, indicating v1.0.4 is significantly outdated or based on an old divergent history.

## Facts
- Branch v1.0.4 is 15 commits ahead and 27,678 commits behind origin/main
- Merge base is 5057eaa3a4d0cbef0e30078418a5115faa62889e
- origin/main is NOT an ancestor of v1.0.4
- The default branch for tgunr/hermes-agent is 'main'
- Git warns that refname 'v1.0.4' is ambiguous

## Concepts
- git branch divergence
- git merge-base
- git ancestor check
- git refname ambiguity

_Importance: 5 · Confidence: 1_
