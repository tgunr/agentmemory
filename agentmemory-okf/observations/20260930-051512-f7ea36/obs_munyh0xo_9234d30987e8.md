---
type: Error
title: Failed to read TUI gateway changes reference file
description: post_tool_call hook for read_file tool
resource: agentmemory://observation/obs_munyh0xo_9234d30987e8
tags: ["file read error", "symlink resolution", "path resolution", "reference documentation", "error"]
timestamp: 2026-09-30T10:21:43.545776+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

The agent attempted to read a reference markdown file documenting TUI gateway changes, but the read operation failed because the path resolved to something that is not a regular file. The error message references /Users/davec/.hermes/hermes-agent, which differs from the requested path, suggesting a symlink or path resolution issue. The file exists (not_found: false) but cannot be read as a regular file.

## Facts
- Requested file: /Users/davec/.hermes/skills/software-development/hermes-ui/references/tui-gateway-changes.md
- Error message: Cannot read '/Users/davec/.hermes/hermes-agent': not a regular file (directory, dangling symlink, FIFO, socket, or device)
- Output fields: content empty, total_lines 0, file_size 0, truncated false, not_found false
- Error indicates path resolved to non-regular file rather than missing file

## Concepts
- file read error
- symlink resolution
- path resolution
- reference documentation

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-ui/references/tui-gateway-changes.md`

_Importance: 3 · Confidence: 1_
