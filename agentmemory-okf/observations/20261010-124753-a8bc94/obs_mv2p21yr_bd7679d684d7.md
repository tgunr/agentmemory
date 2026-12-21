---
type: FileRead
title: Loaded git-workflows merge conflict resolution reference
description: Skill reference read about bulk resolving merge conflicts with the remote branch
resource: agentmemory://observation/obs_mv2p21yr_bd7679d684d7
tags: ["git merge conflict resolution", "git checkout --theirs", "git add", "git diff --check", "bulk conflict resolution", "fileread"]
timestamp: 2026-10-10T17:54:41.134160+00:00
source: agentmemory
session_id: 20261010_124753_a8bc94
importance: 2
confidence: 1
---
# Summary

The agent read the git-workflows skill reference on merge conflict resolution. It captured guidance for accepting remote versions in bulk and verifying the result, which is useful for handling structural conflicts efficiently.

## Facts
- The git-workflows skill reference merge-conflict-resolution.md was loaded successfully.
- Bulk --theirs resolution is recommended when the incoming/remote branch is authoritative, local changes are mechanical or staged elsewhere, the conflict is structural, the remote branch is intended as replacement, or hand-editing many conflict markers should be avoided.
- The documented pattern is git checkout --theirs -- CONFLICTED_FILE_LIST followed by git add CONFLICTED_FILE_LIST.
- Verification uses git diff --check to confirm no leftover conflict markers or whitespace issues remain.
- If local changes must be kept for a specific file, resolve that file individually before running bulk --theirs on the remaining conflicts.

## Concepts
- git merge conflict resolution
- git checkout --theirs
- git add
- git diff --check
- bulk conflict resolution

## Files
- `/Users/davec/.hermes/skills/software-development/git-workflows/references/merge-conflict-resolution.md`

_Importance: 2 · Confidence: 1_
