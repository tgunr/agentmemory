---
type: CommandRun
title: GitHub issue search for Kilo Desktop launch/hang bugs
description: Searched Kilo-Org/kilocode issues via GitHub API for desktop/protocol hang queries
resource: agentmemory://observation/obs_mvatrtbj_5759b0601277
tags: ["GitHub API issue search", "Kilo Desktop launch bug", "desktop hang", "Windows non-ASCII path issue", "commandrun"]
timestamp: 2026-10-16T10:28:50.861292+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

Searched GitHub issues for Kilo Desktop-related bugs around launch failures and hangs. Identified one currently open bug (#14856) about Kilo Desktop not opening, and one open issue (#13843) about indexing failures on Windows with non-ASCII paths. Several related closed issues exist around memory leaks and version releases. This helps establish known desktop stability problems in the kilocode repository.

## Facts
- Ran 5 GitHub API search queries against repo:Kilo-Org/kilocode for terms: "Configuring protocols", "protocols hang", "desktop boot hang", "stuck desktop launch", "Kilo Desktop won't launch"
- Found open issue #14856 (2026-10-06): "[BUG] Kilo Desktop not able to open"
- Found open issue #13843 (2026-09-07): codebase indexing fails on git worktrees with non-ASCII paths on Windows ("Failed to initialize: ENOENT")
- Found closed issue #9046 (2026-04-16): fix native memory leak in Agent Manager git polling on Windows
- Found closed issue #12404 (2026-07-20): OpenCode v1.17.5
- "Kilo Desktop won't launch" query returned 0 results
- Command completed with exit_code 0, no errors

## Concepts
- GitHub API issue search
- Kilo Desktop launch bug
- desktop hang
- Windows non-ASCII path issue

## Files
- `https://api.github.com/search/issues?q=repo:Kilo-Org/kilocode`

_Importance: 4 · Confidence: 1_
