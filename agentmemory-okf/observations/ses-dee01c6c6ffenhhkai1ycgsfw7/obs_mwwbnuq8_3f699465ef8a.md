---
type: CommandRun
title: Check git status and unmerged files
description: Verifying repository state and merge conflicts
resource: agentmemory://observation/obs_mwwbnuq8_3f699465ef8a
tags: ["git status", "git diff", "merge conflicts", "whitespace checking", "commandrun"]
timestamp: 2026-11-25T16:12:31.184Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 1
---
# Summary

The system is checking for unmerged files, potential whitespace issues in the index, and the overall status of the git branch. This is a diagnostic step to ensure a clean working directory before proceeding with further operations.

## Facts
- Command runs git diff to identify unmerged files
- Command runs git diff --cached --check to look for whitespace errors in staged changes
- Command runs git status --short --branch to get a concise summary of the current branch and file status

## Concepts
- git status
- git diff
- merge conflicts
- whitespace checking

_Importance: 3 · Confidence: 1_
