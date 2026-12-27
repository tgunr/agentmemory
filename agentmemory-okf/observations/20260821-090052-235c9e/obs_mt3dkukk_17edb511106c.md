---
type: FileRead
title: Bundled electron-main.mjs git-repo-scan section
description: Read lines 5755-5814 of 27877 in apps/desktop/dist/electron-main.mjs
resource: agentmemory://observation/obs_mt3dkukk_17edb511106c
tags: ["git repo scan", "path normalization", "concurrency limiter", "Electron bundling", "fileread"]
timestamp: 2026-08-21T20:01:44.127034+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Inspected a slice of the bundled Electron main process containing the git-repo-scan logic. The code handles path normalization with home-directory expansion and platform-aware casing, containment checks for scan boundaries, and bounded concurrency for directory traversal. No edits were made.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs (919331 bytes, 27877 lines)
- Bundled module electron/git-repo-scan.ts defines DEFAULT_MAX_DEPTH=3, MAX_CONCURRENCY=32, JUNK_DIRS set (Applications, Library, node_modules, site-packages, vendor, venv)
- normalizeRepoScanPath expands ~ and ~/ paths, resolves relative to homeDir, normalizes, lowercases on win32
- repoScanPathIsWithin uses path.relative to verify candidate is within parent directory
- mapLimit provides concurrency-limited async iteration with cursor-based workers
- Read truncated at line 5814; continuation available via offset=5815

## Concepts
- git repo scan
- path normalization
- concurrency limiter
- Electron bundling

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 2 · Confidence: 1_
