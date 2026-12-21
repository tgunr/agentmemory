---
type: Error
title: du command timed out after 400s on agentmemory directory
description: Disk usage check on /Volumes/ai/agentmemory failed with exit 124
resource: agentmemory://observation/obs_mxoqypd8_183b6bca808b
tags: ["terminal timeout", "exit code 124", "disk usage", "du --exclude ordering", "background execution", "node_modules traversal", "error"]
timestamp: 2026-12-15T13:38:24.620735+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 2
confidence: 1
---
# Summary

The disk usage check against /Volumes/ai/agentmemory timed out after 400 seconds without returning any output, presumably because traversing node_modules (despite the --exclude flag placement after the path) or the volume is too slow/large. The suggestion is to either increase the timeout up to 600s or run the command in the background.

## Facts
- Command: du -sh /Volumes/ai/agentmemory --exclude=node_modules 2>/dev/null; du -sh /Volumes/ai/agentmemory/node_modules 2>/dev/null
- Timeout was set to 400 seconds; command was killed with exit code 124
- No output was produced before the timeout
- Tool hint: raise timeout= (foreground max 600s) or run with background=true and notify_on_complete=true
- Run took 400825 ms

## Concepts
- terminal timeout
- exit code 124
- disk usage
- du --exclude ordering
- background execution
- node_modules traversal

## Files
- `/Volumes/ai/agentmemory`
- `/Volumes/ai/agentmemory/node_modules`

_Importance: 2 · Confidence: 1_
