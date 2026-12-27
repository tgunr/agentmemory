---
type: FileRead
title: Viewed git-workflows skill
description: Class-level skill for branch sync, merges, and conflict resolution
resource: agentmemory://observation/obs_muny3ixk_1d5fe6c68f1f
tags: ["Git merge workflow", "conflict resolution", "remote branch detection", "fileread"]
timestamp: 2026-09-30T10:11:13.686944+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 2
confidence: 1
---
# Summary

The git-workflows skill was read successfully. It documents common Git workflows including remote HEAD detection, bulk conflict resolution favoring the incoming version, post-merge verification, and a standard merge commit message format.

## Facts
- Skill path: /Users/davec/.hermes/skills/software-development/git-workflows/SKILL.md
- Always verify remote HEAD branch before merging; do not assume master (modern repos often use main)
- Command to detect HEAD branch: git remote show origin | grep 'HEAD branch'
- For accepting remote/incoming version on all conflicted files: git checkout --theirs -- <files> then git add <files>
- Post-resolution verification: git diff --check
- Commit format: git commit -m "Merge remote-tracking branch 'origin/<branch>' into <current-branch>"
- Linked reference: references/merge-conflict-resolution.md

## Concepts
- Git merge workflow
- conflict resolution
- remote branch detection

## Files
- `/Users/davec/.hermes/skills/software-development/git-workflows/SKILL.md`

_Importance: 2 · Confidence: 1_
