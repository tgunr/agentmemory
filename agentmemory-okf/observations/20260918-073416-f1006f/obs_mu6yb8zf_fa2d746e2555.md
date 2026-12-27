---
type: CommandRun
title: Mass file deletion detected in agentmemory-okf repository
description: git status shows 32383 deleted files while HEAD tree retains 35284
resource: agentmemory://observation/obs_mu6yb8zf_fa2d746e2555
tags: ["git status", "bulk file deletion", "working tree vs HEAD", "git mirror", "commandrun"]
timestamp: 2026-09-18T12:45:09.050849+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 7
confidence: 1
---
# Summary

A terminal inspection of the agentmemory-okf git repository revealed 32,383 files deleted in the working tree, including algorithm and concept markdown files under graph/. The HEAD commit still references 35,284 files, indicating a recent bulk deletion has not been committed. The repository receives daily automated "okf mirror" commits.

## Facts
- git status --porcelain shows 32383 entries all marked " D" (deleted in working tree, not staged)
- Deleted files include graph/algorithm-*.md and graph/concept-*.md under agentmemory-okf/graph/
- HEAD tree contains 35284 files per git ls-tree -r HEAD --name-only | wc -l
- git reflog shows daily "okf mirror" commits from 2026-09-10 to 2026-09-17 at ~08:xx UTC
- Repository working directory contains observations/, sessions/, and README.md
- Command ran at cwd /Volumes/AI/agentmemory/agentmemory-okf with exit code 0

## Concepts
- git status
- bulk file deletion
- working tree vs HEAD
- git mirror

## Files
- `/Volumes/AI/agentmemory/agentmemory-okf`

_Importance: 7 · Confidence: 1_
