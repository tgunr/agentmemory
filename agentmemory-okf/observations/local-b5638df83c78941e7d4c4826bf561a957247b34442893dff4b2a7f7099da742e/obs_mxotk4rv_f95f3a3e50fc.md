---
type: CommandRun
title: Git history scrubbing with filter-repo
description: Removing sensitive observations from git history
resource: agentmemory://observation/obs_mxotk4rv_f95f3a3e50fc
tags: ["git filter-repo", "history scrubbing", "credential removal", "git history sanitization", "commandrun"]
timestamp: 2026-12-15T14:51:03.595384+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 8
confidence: 1
---
# Summary

The agent executed a git filter-repo command to purge a specific observation file from the repository history using a token replacement file. This is a security measure to ensure leaked credentials or sensitive data are completely removed from the git history.

## Facts
- Used git filter-repo to scrub history
- Replaced text using /tmp/hf-leaked.tokens
- Targeted removal of agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- Operation completed in 37.05 seconds

## Concepts
- git filter-repo
- history scrubbing
- credential removal
- git history sanitization

## Files
- `/tmp/am-scrub/agentmemory`
- `/tmp/hf-leaked.tokens`
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
