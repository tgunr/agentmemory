---
type: FileRead
title: Viewed git-workflows merge conflict resolution reference
description: Skill reference: references/merge-conflict-resolution.md
resource: agentmemory://observation/obs_mxhrg225_10ea711d198c
tags: ["merge conflict resolution", "git checkout --theirs", "git diff --check", "bulk conflict resolution", "fileread"]
timestamp: 2026-12-10T16:17:30.989287+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 2
confidence: 1
---
# Summary

Read the merge-conflict-resolution.md reference from the git-workflows skill. It documents when to use bulk --theirs resolution (remote branch authoritative, mechanical local changes), the exact checkout/add commands, post-resolution verification with git diff --check, and guidance for mixing individual and bulk resolution.

## Facts
- File content documents bulk --theirs resolution pattern for merge conflicts
- Pattern: git checkout --theirs -- <files> then git add <files>
- Verification step: git diff --check to detect leftover markers/whitespace
- Guidance: resolve specific files individually before bulk --theirs on remainder
- Skill name: git-workflows; file type: .md

## Concepts
- merge conflict resolution
- git checkout --theirs
- git diff --check
- bulk conflict resolution

## Files
- `references/merge-conflict-resolution.md`

_Importance: 2 · Confidence: 1_
