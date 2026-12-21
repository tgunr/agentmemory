---
type: CommandRun
title: Inspected sidebar project tree logic and discovered_repos DB
description: Read workspace-groups.ts lines 50-120 and queried ~/.hermes/projects.db discovered_repos
resource: agentmemory://observation/obs_mvxqdjmr_74db7cce373f
tags: ["sidebar project tree", "auto-project detection from git repos", "path normalization and comparison key", "Windows vs POSIX path handling", "NFC/NFD Unicode normalization", "SQLite discovered_repos", "commandrun"]
timestamp: 2026-11-01T11:12:28.320148+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 5
confidence: 1
---
# Summary

The agent inspected how the desktop sidebar auto-assigns sessions to projects by reading the project-tree builder and cross-checking the discovered_repos table in the local projects database. This was likely to verify repo discovery/auto-project behavior or debug path matching inconsistencies between backend and frontend.

## Facts
- sqlite3 -header -column query on ~/.hermes/projects.db discovered_repos produced no rows/output (output began directly with the === sidebar auto-project logic === marker)
- Workspace tree types: SidebarProjectTree (id, label, path, color?, icon?, archived?, isAuto?, isNoProject?, repos, sessionCount, totalTokens?, totalCostUsd?, lastActive?, previewSessions?, sessionIds?) and SidebarWorkspaceTree
- isAuto marks a git repo root auto-promoted (not a user-created projects.db row), deletable/dismissable; isNoProject marks synthetic "Home" bucket holding unclaimed sessions with no folder
- Helpers: segments() strips trailing separators and splits on / or \; normalizePath() strips trailing separators; isWindowsPath() matches drive-letter (C:\…), UNC (\srv, //srv), or backslash-rooted (\wsl.localhost\…), single leading / stays POSIX
- comparisonSegments() NFC-normalizes each segment and lowercases on Windows but stays case-sensitive on POSIX; pathKey() joins with / for canonical comparison key
- NFC/NFD handling exists because macOS file pickers/APFS round-trips can return NFD, and case folding does not unify forms — otherwise an accented project folder would render empty (issue #65014)
- Comment states these helpers mirror backend _is_windows_path and _comparison_segments in tui_gateway/project_tree.py so the live overlay assigns rows to the same project as the backend tree
- sessionIds is the authoritative complete owner set the live overlay keys on, unlike previewSessions (max N most-recent sessions)

## Concepts
- sidebar project tree
- auto-project detection from git repos
- path normalization and comparison key
- Windows vs POSIX path handling
- NFC/NFD Unicode normalization
- SQLite discovered_repos

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
