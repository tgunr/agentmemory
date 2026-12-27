---
type: CommandRun
title: Line ending mismatch: HEAD CRLF vs worktree LF
description: Compared imgtagplus/scanner.py between git HEAD and working tree using od -c
resource: agentmemory://observation/obs_muvcj9kw_0149093d3b80
tags: ["line endings", "CRLF vs LF", "git line ending handling", "commandrun"]
timestamp: 2026-10-05T14:29:45.916771+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal command compared the raw bytes of imgtagplus/scanner.py between git HEAD and the working tree using od -c. The output reveals that the committed version uses CRLF (\r\n) line endings while the working tree uses LF (\n) line endings, indicating a line ending mismatch that could cause unnecessary diffs or checkout noise.

## Facts
- HEAD version of imgtagplus/scanner.py uses CRLF (\r\n) line endings
- Working tree version uses LF (\n) line endings
- Difference visible at byte offset 0000040: HEAD has \r \n, worktree has \n \n
- Command: git show HEAD:imgtagplus/scanner.py | od -c | head -5; od -c imgtagplus/scanner.py | head -5
- Exit code 0, no error output

## Concepts
- line endings
- CRLF vs LF
- git line ending handling

## Files
- `imgtagplus/scanner.py`

_Importance: 4 · Confidence: 1_
