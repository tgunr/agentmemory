---
type: CommandRun
title: basic-memory project directory is a symlink
description: ls and find on /Users/davec/basic-memory
resource: agentmemory://observation/obs_mtg0cxv1_bbb9d518205b
tags: ["symbolic link", "directory structure", "commandrun"]
timestamp: 2026-08-30T16:12:40.425931+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 2
confidence: 0.9
---
# Summary

The terminal command inspected /Users/davec/basic-memory and found it is a symlink to .startup/basic-memory rather than a regular directory. A search for markdown notes within it returned no results, indicating no observations are stored there yet.

## Facts
- /Users/davec/basic-memory is a symbolic link pointing to .startup/basic-memory
- No .md files were found inside the basic-memory directory

## Concepts
- symbolic link
- directory structure

## Files
- `/Users/davec/basic-memory`

_Importance: 2 · Confidence: 0.9_
