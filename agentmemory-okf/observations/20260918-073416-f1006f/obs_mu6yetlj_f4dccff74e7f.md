---
type: discovery
title: Repository Structure and Git Hierarchy Investigation
description: Investigating the relationship between agentmemory and agentmemory-okf
resource: agentmemory://observation/obs_mu6yetlj_f4dccff74e7f
tags: ["git repository structure", "submodule vs directory", "git porcelain status", "discovery"]
timestamp: 2026-09-18T12:47:55.733155+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The agent investigated the file structure and Git state of the agentmemory directory. It confirmed that agentmemory-okf is not a separate Git repository or submodule with its own .git folder, but rather part of the parent repository's working tree, and identified several deleted files within its graph directory.

## Facts
- /Volumes/AI/agentmemory/ is a Git repository.
- agentmemory-okf/ is a subdirectory within the parent repo, but does not have its own .git directory.
- git status shows deleted files in agentmemory-okf/graph/ (algorithm-cholesky-decomposition.md, etc.).
- The parent repository contains recent commits related to "okf mirror".

## Concepts
- git repository structure
- submodule vs directory
- git porcelain status

## Files
- `/Volumes/AI/agentmemory/.git`
- `/Volumes/AI/agentmemory/agentmemory-okf`

_Importance: 5 · Confidence: 1_
