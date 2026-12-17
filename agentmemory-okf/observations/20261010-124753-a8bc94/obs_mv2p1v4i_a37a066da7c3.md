---
type: discovery
title: Retrieve git-workflows skill
description: Accessing specialized Git workflow patterns and troubleshooting guides
resource: agentmemory://observation/obs_mv2p1v4i_a37a066da7c3
tags: ["Git workflows", "merge conflict resolution", "git rebase troubleshooting", "partial clones", "git state machine", "discovery"]
timestamp: 2026-10-10T17:54:32.264904+00:00
source: agentmemory
session_id: 20261010_124753_a8bc94
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'git-workflows' skill documentation. This skill contains critical operational procedures for managing Git branches, resolving conflicts, and diagnosing complex rebase failures in environments with partial clones.

## Facts
- Provides procedures for remote branch detection, specifically checking for 'main' vs 'master'.
- Outlines bulk merge conflict resolution using 'git checkout --theirs'.
- Contains detailed troubleshooting for interrupted rebases, including state machine inspection in .git/rebase-merge/.
- Identifies partial clones (blob:none) as a primary cause of rebase failures and provides diagnostic commands like 'git cat-file -e'.
- Emphasizes preferring 'git rebase --continue' over 'git rebase --abort' to preserve applied picks.

## Concepts
- Git workflows
- merge conflict resolution
- git rebase troubleshooting
- partial clones
- git state machine

## Files
- `git-workflows`

_Importance: 5 · Confidence: 1_
