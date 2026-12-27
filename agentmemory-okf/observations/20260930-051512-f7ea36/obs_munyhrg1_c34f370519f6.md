---
type: FileRead
title: Failed read of appChrome.tsx: path not a regular file
description: Attempted to read TypeScript component at offset 330 with limit 120
resource: agentmemory://observation/obs_munyhrg1_c34f370519f6
tags: ["file reading", "filesystem path resolution error", "fileread"]
timestamp: 2026-09-30T10:22:17.902741+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 2
confidence: 1
---
# Summary

The agent tried to read a portion of a TypeScript UI component file, but the read failed because the path segment /Users/davec/.hermes/hermes-agent is not a regular file (likely a directory). No file content was retrieved, so no code was inspected from this attempt.

## Facts
- Requested file: /Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
- Read parameters: offset 330, limit 120
- Error: Cannot read '/Users/davec/.hermes/hermes-agent': not a regular file (directory, dangling symlink, FIFO, socket, or device)
- Result: empty content, 0 total lines, 0 file size, not found: false

## Concepts
- file reading
- filesystem path resolution error

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 2 · Confidence: 1_
