---
type: Error
title: Failed to read directory as file
description: Attempted to use read_file on a directory path
resource: agentmemory://observation/obs_mv2gt3eo_3aab06b5a6f9
tags: ["file system navigation", "directory vs file", "error"]
timestamp: 2026-10-10T14:03:46.173609+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261010_090031
importance: 1
confidence: 0.9
---
# Summary

The agent attempted to use the read_file tool on a directory path instead of a specific file. This resulted in a tool error because read_file is intended for regular files only.

## Facts
- Path attempted: /Users/davec/.hermes/profiles/ollama/scripts/
- Error: "not a regular file (directory, dangling symlink, FIFO, socket, or device)"

## Concepts
- file system navigation
- directory vs file

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/`

_Importance: 1 · Confidence: 0.9_
