---
type: Error
title: Terminal command blocked by security hardline
description: Attempted find/delete of .DS_Store files in /Volumes/design/Furniture
resource: agentmemory://observation/obs_mw6mkndd_69fd8bd62594
tags: ["security hardline block", "find -delete", ".DS_Store cleanup", "error"]
timestamp: 2026-11-07T16:35:56.879356+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

A terminal command intended to locate and remove .DS_Store files under /Volumes/design/Furniture was blocked by the agent's unconditional security hardline. The filter flagged the find -delete usage as a potential delete of the Python interpreter; the command never ran, so no files were modified. The task must be performed manually outside the agent if needed.

## Facts
- Command attempted: cd /Volumes/design/Furniture then find . -name '.DS_Store' -print -delete, ls -la, mv .DS_Store /tmp/ds_test, ls -la
- Result: BLOCKED (hardline) by security policy; exit_code -1; no output produced
- Block reason cited: recursive/any delete of the Python interpreter this Hermes runtime is running from
- Command not executed; no filesystem changes occurred

## Concepts
- security hardline block
- find -delete
- .DS_Store cleanup

## Files
- `/Volumes/design/Furniture`

_Importance: 5 · Confidence: 1_
