---
type: CommandRun
title: GitHub issue search for Kilo-Org/kilocode
description: Searched issues across multiple queries about shell, desktop, and startup
resource: agentmemory://observation/obs_mvauvpk0_11e8414a7937
tags: ["GitHub API issue search", "repository issue tracking", "Kilo-Org/kilocode", "commandrun"]
timestamp: 2026-10-16T10:59:52.220800+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

Ran a bash loop querying the GitHub REST API for issues in Kilo-Org/kilocode matching various shell, splash, desktop, and startup terms. Results were parsed with Python to show total counts and recent issue numbers/states/dates/titles. Key finding: open issue 15095 reports Internal Terminal on Windows defaults to cmd.exe instead of PowerShell with no shell selection, directly relevant to shell environment configuration.

## Facts
- Tool: terminal; queried GitHub API search/issues for repo:Kilo-Org/kilocode
- Queries: shellEnv, shell-env, %22login+shell%22, splash, %22boot%22+desktop, desktop+slow+startup, desktop+hang
- shellEnv: 1 total (issue 12855 closed)
- shell-env: 173 total; top issues include 15136 closed sync v2.0.30, 15134 open track merged core PRs, 15095 open Windows terminal defaults to cmd.exe no shell selection
- %22login+shell%22: 20 total; includes issue 12874 closed about subagents cannot execute bash due to session deny rule
- desktop+slow+startup: 13 total; includes issue 12753 closed add native world browser tool
- desktop+hang: 20 total; includes issue 13843 open indexing fails on git worktrees with non-ASCII paths on Windows

## Concepts
- GitHub API issue search
- repository issue tracking
- Kilo-Org/kilocode

_Importance: 5 · Confidence: 1_
