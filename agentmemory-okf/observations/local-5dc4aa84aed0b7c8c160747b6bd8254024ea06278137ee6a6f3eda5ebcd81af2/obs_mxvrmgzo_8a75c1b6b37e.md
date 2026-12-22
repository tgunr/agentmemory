---
type: CommandRun
title: Dedupe symlink restore: 666 files restored from canonical copies
description: Python script processed a dedupe report and replaced verified symlinks with regular file copies
resource: agentmemory://observation/obs_mxvrmgzo_8a75c1b6b37e
tags: ["file deduplication", "symlink restoration", "canonical file copy", "commandrun"]
timestamp: 2026-12-20T11:31:16.738585+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 5
confidence: 1
---
# Summary

A Python script parsed a JSON dedupe report containing 3169 entries where duplicates had been replaced with symlinks to canonical files. It verified each symlink still existed, pointed to the expected canonical target, and that the canonical file existed, then removed the symlink and copied the canonical content in its place. 666 symlinks were restored as regular files, 2503 were already regular files needing no change, and zero failed; a restore log was saved for the user.

## Facts
- Report source: /Users/davec/.hermes/profiles/documents/cache/exec/stdout-e209d64ecf14.txt
- Total detail entries: 3169; errors: 0
- Successful symlink entries to restore: 3169
- Restored (symlink removed, canonical copied): 666
- Already regular files (no change needed): 2503
- Failed restores: 0
- Restore log written to: /Users/davec/.hermes/profiles/documents/cache/scratch/dedupe_restore_log.json
- Execution duration: 0.34 seconds; exit code 0

## Concepts
- file deduplication
- symlink restoration
- canonical file copy

## Files
- `/Users/davec/.hermes/profiles/documents/cache/exec/stdout-e209d64ecf14.txt`
- `/Users/davec/.hermes/profiles/documents/cache/scratch/dedupe_restore_log.json`

_Importance: 5 · Confidence: 1_
