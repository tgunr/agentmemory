---
type: CommandRun
title: Search for build stamps and content hashes
description: Searching for build metadata and content hashing logic in hermes-agent
resource: agentmemory://observation/obs_mxnm35qa_4f8cc3382daa
tags: ["build metadata", "content hashing", "desktop build stamp", "commandrun"]
timestamp: 2026-12-14T18:34:08.194317+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 3
confidence: 1
---
# Summary

The agent attempted to locate how build stamps and content hashes are defined or used within the hermes-agent codebase. The search yielded no direct matches in the specified file patterns, suggesting these terms might be named differently or located in different files.

## Facts
- Command searched for "desktop-build-stamp" or "build-stamp" in hermes_cli/source_build*.py and hermes_cli/desktop*.py
- Command searched for "contentHash" in all .py files, excluding worktrees
- Command searched for "contentHash" in apps/desktop/scripts/*.mjs
- The command execution returned no output (empty string) with exit code 0

## Concepts
- build metadata
- content hashing
- desktop build stamp

## Files
- `hermes_cli/source_build*.py`
- `hermes_cli/desktop*.py`
- `apps/desktop/scripts/*.mjs`

_Importance: 3 · Confidence: 1_
