---
type: FileRead
title: Viewed git-workflows skill
description: Class-level Git workflow patterns for merges and conflict resolution
resource: agentmemory://observation/obs_muvdfbzg_726c5385fe21
tags: ["Git merge conflict resolution", "Remote branch detection", "git checkout --theirs", "fileread"]
timestamp: 2026-10-05T14:54:42.022865+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

The git-workflows skill was loaded successfully. It provides standard patterns for remote branch detection, bulk conflict resolution favoring the incoming version, post-resolution verification, and commit formatting.

## Facts
- Skill path: software-development/git-workflows/SKILL.md
- Always verify remote HEAD branch before merging; modern repos often use main, not master
- For bulk conflict resolution accepting remote/incoming version: git checkout --theirs -- files then git add files
- Verify no leftover markers or whitespace: git diff --check
- Commit message pattern: "Merge remote-tracking branch 'origin/<branch>' into <current-branch>"
- Linked reference: references/merge-conflict-resolution.md

## Concepts
- Git merge conflict resolution
- Remote branch detection
- git checkout --theirs

## Files
- `software-development/git-workflows/SKILL.md`

_Importance: 2 · Confidence: 1_
