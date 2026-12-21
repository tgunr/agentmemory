---
type: CommandRun
title: Dry-run git add check in FactorWork shows only .gitmodules pending
description: Pre-staging verification in /Volumes/alpha/sources/FactorWork before committing changes
resource: agentmemory://observation/obs_mwa6gu47_484e8cc8ef37
tags: ["git add dry run", "git submodule status", "gitlinks / submodule pointers", ".gitmodules", "commandrun"]
timestamp: 2026-11-10T04:16:09.844029+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 3
confidence: 1
---
# Summary

A dry-run `git add -A -n` was executed in the FactorWork repo to preview staging without modifying the index. It showed only `.gitmodules` as a pending addition, while the `fuel` submodule exists in the index as a gitlink but is not checked out locally, which may explain the staged/working-tree discrepancy.

## Facts
- Repository working directory: /Volumes/alpha/sources/FactorWork
- `git add -A -n` dry run reported exactly 1 line: "add '.gitmodules'" — no other files were pending staging
- Python analysis of the dry-run output counted 1 top-level path, `.gitmodules`
- Submodule `fuel` is at commit 6d0e98494f89d8b7dcfcae4cf83775562bf44ea9 and is not checked out (submodule status prefix `-`)
- `git ls-files -s` shows `fuel` as a gitlink (mode 160000) in the index
- Command completed with exit code 0 and no errors

## Concepts
- git add dry run
- git submodule status
- gitlinks / submodule pointers
- .gitmodules

## Files
- `/Volumes/alpha/sources/FactorWork`

_Importance: 3 · Confidence: 1_
