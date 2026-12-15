---
type: Search
title: Search for git remote and branch keywords
description: Searching scripts/pre_push.py for branch and remote management logic
resource: agentmemory://observation/obs_mxnl6qty_afe4c4c8268b
tags: ["git pre-push hook", "merge-base", "diff-based linting", "gitio", "search"]
timestamp: 2026-12-14T18:08:55.894511+00:00
source: agentmemory
session_id: local-1137f7085b718519b9e6eb0b02279f64604e62fe748871abdd688cefb0d501f4
importance: 5
confidence: 1
---
# Summary

The user searched for branch and remote-related keywords within the pre-push script. The results reveal how the script determines the comparison base for linting and type-checking changed files during a push.

## Facts
- The search pattern 'upstream|origin|remote|protected|main' returned 73 matches.
- scripts/pre_push.py implements a fast, changed-files-only pre-push check.
- The script uses git merge-base to identify differences between local and remote branches.
- Logic includes handling of origin/main and main as default bases.
- The script handles git pre-push hook input via stdin (local_sha, remote_sha).

## Concepts
- git pre-push hook
- merge-base
- diff-based linting
- gitio

## Files
- `scripts/pre_push.py`

_Importance: 5 · Confidence: 1_
