---
type: CommandRun
title: Git status and diff check
description: Verifying staged changes and unmerged files
resource: agentmemory://observation/obs_mwwbfb3x_ccd22d639812
tags: ["git diff", "git status", "merge conflicts", "whitespace check", "commandrun"]
timestamp: 2026-11-25T16:05:52.509Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 1
---
# Summary

The agent is checking the state of the git index, specifically looking for whitespace issues, merge conflicts, and the current branch status. This is a preparatory step to ensure a clean working directory before proceeding with commits or further edits.

## Facts
- Command checks for whitespace errors in staged files via git diff --cached --check
- Command identifies unmerged files using git diff --name-only --diff-filter=U
- Command retrieves a short-format branch status

## Concepts
- git diff
- git status
- merge conflicts
- whitespace check

_Importance: 3 · Confidence: 1_
