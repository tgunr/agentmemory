---
type: CommandRun
title: Backed up .git directory before filter-repo operation
description: Copied repo git metadata to /tmp/am-scrub/git-backup-before-filterreo
resource: agentmemory://observation/obs_mxotj7jx_3299caf13aba
tags: ["git filter-repo", "git history rewrite", "git backup", "repository scrubbing", "commandrun"]
timestamp: 2026-12-15T14:50:20.541826+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 5
confidence: 1
---
# Summary

The agent created a full copy of the repository's .git directory (112M) to /tmp/am-scrub/git-backup-before-filterreo, verified by BACKUP_OK and a du check. This provides a safety checkpoint before running git filter-repo to scrub history in the agentmemory repo.

## Facts
- Command: cp -a .git /tmp/am-scrub/git-backup-before-filterreo
- Ran in directory /tmp/am-scrub/agentmemory
- Output: BACKUP_OK, backup size 112M
- Exit code 0; timeout 300; duration 839ms
- Backup name implies preparation for a git filter-repo rewrite

## Concepts
- git filter-repo
- git history rewrite
- git backup
- repository scrubbing

## Files
- `/tmp/am-scrub/agentmemory/.git`
- `/tmp/am-scrub/git-backup-before-filterreo`

_Importance: 5 · Confidence: 1_
