---
type: CommandRun
title: Check running git and linting processes
description: Executing pgrep to monitor background tasks
resource: agentmemory://observation/obs_mwwawjkb_20c31a5e76fa
tags: ["process monitoring", "git workflow", "linting", "commandrun"]
timestamp: 2026-11-25T15:51:17.003Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 2
confidence: 0.9
---
# Summary

The agent is checking for active git operations (rebase, commit) and linting processes (ruff, custom scripts) to avoid race conditions or conflicts during file operations.

## Facts
- Command: pgrep -laf 'git rebase|git commit|scripts/check|ruff'

## Concepts
- process monitoring
- git workflow
- linting

_Importance: 2 · Confidence: 0.9_
