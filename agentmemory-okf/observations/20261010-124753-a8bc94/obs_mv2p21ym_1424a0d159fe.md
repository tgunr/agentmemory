---
type: FileRead
title: Read Git Workflow Reference
description: references/rebase-partial-clone.md
resource: agentmemory://observation/obs_mv2p21ym_1424a0d159fe
tags: ["git partial clone", "git rebase", "promisor remote", "blob:none", "git rebase-merge", "fileread"]
timestamp: 2026-10-10T17:54:41.130908+00:00
source: agentmemory
session_id: 20261010_124753_a8bc94
importance: 3
confidence: 1
---
# Summary

The agent retrieved a technical reference guide for managing git rebases that fail during partial clones. This document provides specific troubleshooting steps for when the promisor remote fails to provide necessary blobs or commits.

## Facts
- Explains how to handle interrupted rebases in `blob:none` partial clones.
- Identifies common failure error: `fatal: remote error: upload-pack: not our ref <sha>`.
- Rebase state is stored in the `rebase-merge/` directory within the absolute git directory.
- Triage steps include confirming rebase status, classifying missing objects via `git cat-file`, and retrying with `git rebase --continue`.
- Warns against dropping picks in `git-rebase-todo` or using `git rebase --abort` for long chains.

## Concepts
- git partial clone
- git rebase
- promisor remote
- blob:none
- git rebase-merge

## Files
- `references/rebase-partial-clone.md`

_Importance: 3 · Confidence: 1_
