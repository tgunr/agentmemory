---
type: file_write
title: Expanded merge conflict resolution documentation
description: post_tool_call hook confirmed successful write of detailed merge resolution guide
resource: agentmemory://observation/obs_mxhrh0rn_14b01a19b3f0
tags: ["merge conflict resolution", "git merge auditing", "bulk --theirs resolution", "file_write"]
timestamp: 2026-12-10T16:18:15.971249+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

A documentation update was applied that significantly expands merge conflict resolution guidance, adding a full auditing procedure for verifying one-sided `--theirs` resolutions before committing. The change ensures teams compare resolutions against all three merge sides (ours, theirs, base) and grep for dropped symbols to catch silent data loss. This matters because `git status` can show all conflicts fixed while important changes from one side were accidentally dropped.

## Facts
- Tool call completed successfully with status ok and no error (373ms duration)
- Two operations performed: patch to git-workflows and write_file creating references/merge-conflict-resolution.md
- Added auditing procedure for one-sided conflict resolutions before committing a merge
- Guidance covers comparing staged blobs against HEAD, MERGE_HEAD, and merge base for every conflicted path
- Warns that one-sided resolutions can drop changes, causing NameError/AttributeError or duplicated syntax errors
- Recommends running affected Python and TypeScript test suites, not just git status

## Concepts
- merge conflict resolution
- git merge auditing
- bulk --theirs resolution

## Files
- `references/merge-conflict-resolution.md`
- `git-workflows`

_Importance: 6 · Confidence: 1_
