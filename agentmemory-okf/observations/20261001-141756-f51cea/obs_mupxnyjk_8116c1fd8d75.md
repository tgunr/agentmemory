---
type: CommandRun
title: CLI flags --no-vector and --vector-px present in worktree only
description: Checked imgtagplus/cli.py in the imgtagplus-fork repo to see whether vector-related CLI options exist in HEAD vs working tree
resource: agentmemory://observation/obs_mupxnyjk_8116c1fd8d75
tags: ["git show HEAD file inspection", "git diff working tree vs HEAD", "CLI argument parsing flags", "commandrun"]
timestamp: 2026-10-01T19:34:39.771083+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

A terminal command compared the committed HEAD version of imgtagplus/cli.py against the working tree to locate CLI options related to vector handling. HEAD contains no such options, while the working tree adds --no-vector (line 317) and --vector-px (line 323), confirmed as uncommitted diff additions.

## Facts
- Running git show HEAD:imgtagplus/cli.py piped to grep for "no.vector" or "vector.px" returned no matches, so HEAD has neither flag.
- Working-tree imgtagplus/cli.py line 317 contains "--no-vector" and line 323 contains "--vector-px".
- git diff imgtagplus/cli.py shows both lines as additions (prefixed with +), indicating they are uncommitted local changes.

## Concepts
- git show HEAD file inspection
- git diff working tree vs HEAD
- CLI argument parsing flags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
