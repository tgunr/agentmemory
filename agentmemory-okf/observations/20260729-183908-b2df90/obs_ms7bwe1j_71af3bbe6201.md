---
type: file_edit
title: Update troubleshooting guide for git resets
description: Patching session reference documentation with technical safeguards
resource: agentmemory://observation/obs_ms7bwe1j_71af3bbe6201
tags: ["git reset --hard", "detached HEAD", "git rev-list", "upstream vs local divergence", "git backup branch pattern", "file_edit"]
timestamp: 2026-07-30T09:46:05.715531+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 5
confidence: 1
---
# Summary

The documentation was updated to provide a safer, more technical protocol for handling git reset operations. It specifically addresses how to distinguish between local divergence and upstream lag, how to avoid detached HEAD states, and how to maintain data safety via backup branches.

## Facts
- Added instructions for quantifying divergence using `git rev-list --left-right --count`.
- Documented the "detached HEAD" pitfall when checking out `upstream/main`.
- Recommended a backup branch pattern (`git branch backup/<name> <sha>`) before destructive resets.
- Added guidance on filtering out "bump" commits (metadata noise) from session summaries.

## Concepts
- git reset --hard
- detached HEAD
- git rev-list
- upstream vs local divergence
- git backup branch pattern

## Files
- `references/session-2026-07-29b-reset-to-upstream.md`

_Importance: 5 · Confidence: 1_
