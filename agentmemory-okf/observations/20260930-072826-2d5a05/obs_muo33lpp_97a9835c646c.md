---
type: Error
title: Git commands fail with Resource deadlock avoided
description: Working directory: /Users/davec/Desktop/DXF
resource: agentmemory://observation/obs_muo33lpp_97a9835c646c
tags: ["git", "mmap", "Resource deadlock avoided", "filesystem error", "error"]
timestamp: 2026-09-30T12:31:15.369544+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 5
confidence: 1
---
# Summary

The user attempted to inspect git history and status in the DXF repository, but every git operation failed with mmap and indexing errors citing "Resource deadlock avoided." This indicates a low-level filesystem or memory-mapping issue preventing git from reading the repository index and config files, blocking inspection of the repo state despite a zero exit code.

## Facts
- Ran git log --oneline -8 and git status --short in /Users/davec/Desktop/DXF
- git log failed: fatal: mmap failed: Resource deadlock avoided
- git status failed: error: read error while indexing .gitignore and .gitmodules: Resource deadlock avoided
- Exit code was 0 despite fatal errors in output

## Concepts
- git
- mmap
- Resource deadlock avoided
- filesystem error

## Files
- `/Users/davec/Desktop/DXF`

_Importance: 5 · Confidence: 1_
