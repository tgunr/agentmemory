---
type: CommandRun
title: Check git status and merge conflicts
description: Running diagnostic git commands
resource: agentmemory://observation/obs_mwwblp6q_9e649ef83a58
tags: ["git merge conflict", "git whitespace check", "git status", "commandrun"]
timestamp: 2026-11-25T16:10:50.690Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 1
---
# Summary

The user is checking the current state of the git repository, specifically looking for unresolved merge conflicts, whitespace issues in the index, and a brief summary of the branch status.

## Facts
- git diff --name-only --diff-filter=U is used to identify unmerged files
- git diff --cached --check is used to check for whitespace errors in staged changes
- git status --short --branch is used to get a concise repository status

## Concepts
- git merge conflict
- git whitespace check
- git status

_Importance: 3 · Confidence: 1_
