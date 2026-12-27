---
type: FileRead
title: Read electron-main.mjs showing dashboard-ready and git binary resolution
description: Lines 19715-19734 of 27877, truncated
resource: agentmemory://observation/obs_mt3dugwn_fe3de79802a9
tags: ["Electron main process", "file ready marker", "git binary resolution", "fileread"]
timestamp: 2026-08-21T20:09:12.980798+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read a section of the bundled electron main process revealing two utility functions: one that creates a unique dashboard-ready marker file, and another that resolves the git binary location with Windows-specific fallback paths. The file is large and the read was truncated, indicating more content follows.

## Facts
- makeDashboardReadyFile() writes a marker file in userData/backend-ready named dashboard-{pid}-{timestamp}-{randomHex}.json
- resolveGitBinary() caches the git path; on non-Windows uses findOnPath("git") || "git", on Windows checks LOCALAPPDATA/hermes/git/{cmd,bin}/git.exe
- Source file is 919331 bytes with 27877 lines; read was truncated at offset 19715 with limit 20

## Concepts
- Electron main process
- file ready marker
- git binary resolution

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 4 · Confidence: 1_
