---
type: discovery
title: View skill: git-recovery
description: Detailed diagnostic and recovery workflows for lost Git changes
resource: agentmemory://observation/obs_mvvlmtvo_d93179c0bbdb
tags: ["git recovery", "silent merge drop", "git log -S", "merge conflict resolution", "git reflog", "discovery"]
timestamp: 2026-10-30T23:24:11.062621+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 3
confidence: 1
---
# Summary

The user retrieved the 'git-recovery' skill, which contains specialized workflows for locating code that disappeared during merges or rebases. This is a critical reference for troubleshooting lost changes in the Git DAG.

## Facts
- Skill name: git-recovery
- Focuses on diagnosing silent merge drops, orphaned commits, and missing code.
- Provides specific commands for searching via content (-S), viewing diffs (git show), and tracking commit reachability (git branch --contains).
- Identifies silent conflict resolution as a primary cause of lost code.
- Recommends manual re-application of diffs over re-running complex merges/rebases.

## Concepts
- git recovery
- silent merge drop
- git log -S
- merge conflict resolution
- git reflog

_Importance: 3 · Confidence: 1_
