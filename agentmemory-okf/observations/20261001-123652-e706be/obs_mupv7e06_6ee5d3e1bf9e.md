---
type: file_edit
title: Updated API.md directory listing docs to remove sandbox behavior
description: Patch to docs/API.md changing default start path, example response, and 403 error detail
resource: agentmemory://observation/obs_mupv7e06_6ee5d3e1bf9e
tags: ["API documentation", "file system sandboxing", "HTTP 403 permission errors", "directory listing endpoint", "file_edit"]
timestamp: 2026-10-01T18:25:47.427415+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

A patch updated the directory listing API documentation in docs/API.md to reflect a non-sandboxed behavior: empty paths start at the user's home directory, examples show sandbox: false, and 403 errors use a generic permission message. This aligns the documentation with a simplified API spec and removes prior sandbox-specific branches.

## Facts
- Removed sandbox-root/home-directory branching from behavior docs: empty path now always starts from the user's home directory
- Example success response changed to show current_path /Users/example, item paths without /sandbox, and sandbox: false
- 403 error description simplified to "Permission denied"; removed the "Path outside sandbox or permission denied" wording
- Example error JSON changed from {"detail": "Access denied: Path is outside the sandbox"} to {"detail": "Permission denied reading directory"}
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md

## Concepts
- API documentation
- file system sandboxing
- HTTP 403 permission errors
- directory listing endpoint

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`

_Importance: 4 · Confidence: 1_
