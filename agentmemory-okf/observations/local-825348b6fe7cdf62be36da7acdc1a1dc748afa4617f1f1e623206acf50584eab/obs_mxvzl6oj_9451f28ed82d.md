---
type: Error
title: File search failed due to macOS resource deadlock on Nextcloud files
description: search_files for "*freefall*" under /Users/davec
resource: agentmemory://observation/obs_mxvzl6oj_9451f28ed82d
tags: ["file search", "ripgrep", "macOS resource deadlock", "Nextcloud CloudStorage", "error"]
timestamp: 2026-12-20T15:14:13.651947+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A file search for "*freefall*" under /Users/davec failed after ~11 seconds because ripgrep encountered macOS error 11 (resource deadlock avoided) on multiple files in Nextcloud CloudStorage. The errors occurred on .app bundles and Xcode projects, likely due to cloud sync file locking. No matching files were found because the search aborted on these locked paths.

## Facts
- Tool: search_files, pattern: "*freefall*", path: /Users/davec, limit: 60
- Error: ripgrep returned "Resource deadlock avoided (os error 11)" on multiple files under Nextcloud CloudStorage
- Affected files include Marten.app, Marten Demo.app, and multiple Xcode projects (.xcodeproj)
- Duration: 11324 ms, status: error, is_error: true
- Task ID: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab

## Concepts
- file search
- ripgrep
- macOS resource deadlock
- Nextcloud CloudStorage

## Files
- `/Users/davec`

_Importance: 5 · Confidence: 1_
