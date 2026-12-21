---
type: Error
title: read_file invoked with shell command as path
description: post_tool_call hook recorded failed file read attempt
resource: agentmemory://observation/obs_mvmgxj8w_b493c4fa4047
tags: ["file read error", "shell command injection", "path validation", "error"]
timestamp: 2026-10-24T14:02:36.845721+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 2
confidence: 1
---
# Summary

The read_file tool was called with a path containing shell redirection and piping syntax instead of a valid filesystem path, producing a file-not-found error. This indicates a mismatch between the intended file read operation and shell command execution.

## Facts
- Tool: read_file
- Requested path: /Users/davec/.bash_profile 2>&1 | head -10
- Error: File not found
- not_found: true, total_lines: 0, file_size: 0

## Concepts
- file read error
- shell command injection
- path validation

## Files
- `/Users/davec/.bash_profile 2>&1 | head -10`

_Importance: 2 · Confidence: 1_
