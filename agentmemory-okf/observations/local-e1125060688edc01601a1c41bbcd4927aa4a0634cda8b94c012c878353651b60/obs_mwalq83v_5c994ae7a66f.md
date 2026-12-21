---
type: CommandRun
title: FactorWork repository history and .git size
description: Git history checks run in /Volumes/alpha/sources/FactorWork
resource: agentmemory://observation/obs_mwalq83v_5c994ae7a66f
tags: ["git history", "git log --follow", "git full-history", "repository archaeology", "Factor language", "commandrun"]
timestamp: 2026-11-10T11:23:21.865866+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 4
confidence: 1
---
# Summary

The command audited FactorWork's historical commit activity by file, folder, and sample directories. It shows an older 2011-12-09 start for folder/ and 48 commits following extensions/extensions.factor, while FactorFinder has the highest sampled full-history count at 62.

## Facts
- Command ran in /Volumes/alpha/sources/FactorWork and exited 0.
- git log --follow for extensions/extensions.factor reports 48 commits total; the last four log entries shown are dated 2012-07-16: 30d7d65 Stoptracking extensions, mikrotik; c7a5f14 Deleted files; 62ae545 First edition.; and f0a36eb Added submodules extensions and mikrotik.
- git log --full-history --reverse for folder/ starts with 2011-12-09 e26ffa9 First Edition, then 2011-12-09 43fd640 Factored bump-name and corrected problem when no extension, then 2011-12-18 d99cc4d Corrected code per rien suggestions. Added to-folder methods for directory-entry and string classes.
- Full-history commit counts by directory: acl 16, tools 16, FactorFinder 62.
- The repository .git directory is 19M.

## Concepts
- git history
- git log --follow
- git full-history
- repository archaeology
- Factor language

## Files
- `/Volumes/alpha/sources/FactorWork/extensions/extensions.factor`

_Importance: 4 · Confidence: 1_
