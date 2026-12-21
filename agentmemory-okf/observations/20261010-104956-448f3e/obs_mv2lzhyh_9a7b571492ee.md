---
type: CommandRun
title: Compared HEAD vs BASE versions of source_releases.py for ancestry logic
description: Git show :1: and :2: blob comparison grepping _head_containing, resolve_source_target, ancestry-path
resource: agentmemory://observation/obs_mv2lzhyh_9a7b571492ee
tags: ["git merge-base --is-ancestor", "git rev-list --ancestry-path", "_head_containing function", "resolve_source_target function", "commandrun"]
timestamp: 2026-10-10T16:28:43.046372+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 5
confidence: 1
---
# Summary

Inspected two in-memory git blob versions of hermes_cli/source_releases.py to compare how HEAD and BASE resolve source/target commits. The BASE version relies on a `_head_containing` helper using `merge-base --is-ancestor`, while HEAD inlines ancestry-path `rev-list` logic inside `resolve_source_target`. This reveals a refactoring of ancestry-checking logic between the two versions.

## Facts
- Command used `git show :2:hermes_cli/source_releases.py` for HEAD and `git show :1:hermes_cli/source_releases.py` for BASE
- HEAD version defines `resolve_source_target` at line 75 and uses `rev-list --ancestry-path` at line 146
- BASE version calls `_head_containing` at line 89, defines it at line 97, and uses `merge-base --is-ancestor` at lines 109-110
- BASE also has a second `rev-list --ancestry-path` usage at line 187
- Exit code 0, no error output

## Concepts
- git merge-base --is-ancestor
- git rev-list --ancestry-path
- _head_containing function
- resolve_source_target function

## Files
- `hermes_cli/source_releases.py`

_Importance: 5 · Confidence: 1_
