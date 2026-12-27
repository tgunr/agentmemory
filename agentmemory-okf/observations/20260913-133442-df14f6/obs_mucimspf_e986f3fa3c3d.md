---
type: CommandRun
title: Permission denied listing user Documents directory
description: Terminal command ls failed with Operation not permitted
resource: agentmemory://observation/obs_mucimspf_e986f3fa3c3d
tags: ["file permissions", "terminal command execution", "Operation not permitted", "macOS directory access restriction", "commandrun"]
timestamp: 2026-09-22T10:12:51.023591+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list /Users/davec/Documents/ but received an "Operation not permitted" error. The command merged stderr into stdout via 2>&1 and piped to head, exiting with code 0 despite the permission failure. This indicates restricted filesystem access for the specified directory.

## Facts
- Command: ls -la /Users/davec/Documents/ 2>&1 | head -20
- Error: Operation not permitted for /Users/davec/Documents/
- Exit code: 0
- Output contained error message and "total 0"

## Concepts
- file permissions
- terminal command execution
- Operation not permitted
- macOS directory access restriction

## Files
- `/Users/davec/Documents/`

_Importance: 4 · Confidence: 1_
