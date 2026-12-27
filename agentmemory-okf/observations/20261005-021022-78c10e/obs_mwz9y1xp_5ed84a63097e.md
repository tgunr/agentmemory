---
type: CommandRun
title: Terminal command failed with git mmap deadlock error
description: grep __version__ in imgtagplus files then git show HEAD
resource: agentmemory://observation/obs_mwz9y1xp_5ed84a63097e
tags: ["git mmap resource deadlock", "__version__", "terminal command", "commandrun"]
timestamp: 2026-11-27T17:47:46.381908+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal command searched for __version__ references in imgtagplus/cli.py and imgtagplus/__init__.py, then attempted git show on __init__.py. The grep succeeded, showing __version__ is imported and used in cli.py, but git show failed with an mmap resource deadlock error (exit 128), causing the overall command to error.

## Facts
- Command: grep -n "__version__" imgtagplus/cli.py imgtagplus/__init__.py 2&1; echo "=== git show __init__ ==="; git show HEAD:imgtagplus/__init__.py 2&1
- Workdir: /Users/davec/Desktop/DXF/imgtagplus
- Grep found __version__ import at imgtagplus/cli.py:18 and usage at cli.py:255
- git show HEAD:imgtagplus/__init__.py failed with "fatal: mmap failed: Resource deadlock avoided"
- Exit code 128, is_error true, status error, duration 182ms

## Concepts
- git mmap resource deadlock
- __version__
- terminal command

## Files
- `imgtagplus/cli.py`
- `imgtagplus/__init__.py`

_Importance: 4 · Confidence: 1_
