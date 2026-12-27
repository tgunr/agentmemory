---
type: Error
title: Git commands fail with mmap Resource deadlock avoided
description: Terminal git operations in /Users/davec/Desktop/DXF
resource: agentmemory://observation/obs_muo09f7y_43d10cfc030a
tags: ["git mmap error", "Resource deadlock avoided", "macOS resource deadlock", "git repository access failure", "error"]
timestamp: 2026-09-30T11:11:48.043588+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to inspect git history and status in the DXF project directory, but every git operation failed with mmap "Resource deadlock avoided" errors. This system-level memory mapping issue prevented reading project.yml, .gitignore, and .gitmodules, blocking all repository introspection.

## Facts
- Working directory: /Users/davec/Desktop/DXF
- Commands attempted: git show HEAD:project.yml, git log --oneline -5, git status -sb
- All git operations failed with "fatal: mmap failed: Resource deadlock avoided"
- Additional errors: read error while indexing .gitignore and .gitmodules
- Exit code reported as 0 despite command failures

## Concepts
- git mmap error
- Resource deadlock avoided
- macOS resource deadlock
- git repository access failure

## Files
- `/Users/davec/Desktop/DXF`
- `/Users/davec/Desktop/DXF/project.yml`
- `/Users/davec/Desktop/DXF/.gitignore`
- `/Users/davec/Desktop/DXF/.gitmodules`

_Importance: 5 · Confidence: 1_
