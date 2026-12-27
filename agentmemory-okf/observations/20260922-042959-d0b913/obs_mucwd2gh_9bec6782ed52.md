---
type: discovery
title: Viewed git-workflows skill documentation
description: Retrieved Git merge and conflict resolution procedures
resource: agentmemory://observation/obs_mucwd2gh_9bec6782ed52
tags: ["Git merge conflict resolution", "branch synchronization", "git-workflows", "discovery"]
timestamp: 2026-09-22T16:37:11.728196+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent viewed the git-workflows skill documentation, which provides class-level Git procedures for branch synchronization, merges, and conflict resolution. The skill includes specific commands for detecting remote HEAD branches, accepting remote versions in bulk during conflicts, verifying no conflict markers remain, and committing merges.

## Facts
- Skill name: git-workflows
- Description: Use when merging branches or resolving Git conflicts
- Path: software-development/git-workflows/SKILL.md
- Commands include: git remote show origin | grep 'HEAD branch', git checkout --theirs, git add, git diff --check, git commit
- References references/merge-conflict-resolution.md
- readiness_status: available

## Concepts
- Git merge conflict resolution
- branch synchronization
- git-workflows

## Files
- `software-development/git-workflows/SKILL.md`

_Importance: 3 · Confidence: 1_
