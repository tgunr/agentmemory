---
type: CommandRun
title: Git investigation of _resolve_hermes_bin across branches
description: Compared tg/main and tg/local branches for Hermes CLI binary resolution function
resource: agentmemory://observation/obs_munxfuky_86f0827c3337
tags: ["git branch comparison", "_resolve_hermes_bin", "Hermes CLI binary resolution", "commandrun"]
timestamp: 2026-09-30T09:52:49.039546+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

A terminal command inspected git history to determine whether _resolve_hermes_bin exists in tg/main and tg/local branches of gateway/run.py. The function resolves the Hermes update command as argv parts, preferring PATH lookup and falling back to venv module invocation. Both branches contain it, with tg/local being an older branch whose merge base with main dates to September 5, while main has 13273 additional commits.

## Facts
- tg/main:gateway/run.py contains _resolve_hermes_bin() at line 3831, returns Optional[list[str]]
- Function tries shutil.which("hermes") first, then sys.executable -m hermes_cli.main as fallback
- tg/local branch also has _resolve_hermes_bin (count 1) and module hermes_cli/kanban_db_dispatch.py
- Merge-base of tg/local vs main is f58fcc8118 (2026-09-05); main is 13273 commits ahead of tg/local

## Concepts
- git branch comparison
- _resolve_hermes_bin
- Hermes CLI binary resolution

## Files
- `gateway/run.py`
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
