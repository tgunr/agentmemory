---
type: CommandRun
title: Check for unmerged files and whitespace errors
description: Running git status and linting checks via git diff
resource: agentmemory://observation/obs_mww6e1un_53b209e6e81a
tags: ["git merge conflict detection", "whitespace validation", "git diff filter", "commandrun"]
timestamp: 2026-11-25T13:44:55.775Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 0.9
---
# Summary

The agent is verifying the state of the working directory for merge conflicts and ensuring that staged changes adhere to whitespace standards. This is a pre-commit or pre-merge validation step.

## Facts
- Command checks for unmerged files using git diff --name-only --diff-filter=U
- Command checks for whitespace errors in staged changes using git diff --cached --check

## Concepts
- git merge conflict detection
- whitespace validation
- git diff filter

_Importance: 3 · Confidence: 0.9_
