---
type: CommandRun
title: Check for unmerged files and whitespace errors
description: Running git diff commands to inspect repository state
resource: agentmemory://observation/obs_mwwbqedw_1723c4f1739e
tags: ["git merge conflict", "whitespace errors", "git diff", "commandrun"]
timestamp: 2026-11-25T16:14:29.972Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 0.9
---
# Summary

The user is verifying the state of the working directory for merge conflicts and ensuring that staged changes adhere to whitespace standards. This is a preventative measure before committing or merging code.

## Facts
- Command checks for unmerged files using git diff --name-only --diff-filter=U
- Command checks for whitespace/formatting issues in staged changes using git diff --cached --check

## Concepts
- git merge conflict
- whitespace errors
- git diff

_Importance: 3 · Confidence: 0.9_
