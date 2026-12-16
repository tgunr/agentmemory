---
type: Error
title: Git command failed: unknown revision
description: Attempted to compare git stats and tree states between two hashes
resource: agentmemory://observation/obs_mxotoqpl_8d1674556a6c
tags: ["git revision error", "git diff", "git tree object", "error"]
timestamp: 2026-12-15T14:54:38.649585+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 3
confidence: 1
---
# Summary

The agent attempted to run a git diff and tree comparison between two specific commits, but the first commit hash (fa43a93b9) could not be found in the local repository. This prevents the verification of changes or tree structure differences.

## Facts
- Command executed: git diff fa43a93b9 45d8b4518 --stat | tail -3
- Error code: 128
- Error message: fatal: ambiguous argument 'fa43a93b9': unknown revision or path not in the working tree.
- Working directory: /tmp/am-scrub/agentmemory

## Concepts
- git revision error
- git diff
- git tree object

## Files
- `/tmp/am-scrub/agentmemory`

_Importance: 3 · Confidence: 1_
