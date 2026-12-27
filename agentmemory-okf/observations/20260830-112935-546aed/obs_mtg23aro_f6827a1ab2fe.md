---
type: CommandRun
title: Check basic-memory CLI availability and data locations
description: Terminal probe for basic-memory install, env vars, and sqlite files; find timed out
resource: agentmemory://observation/obs_mtg23aro_f6827a1ab2fe
tags: ["basic-memory CLI", "sqlite data location", "python module import check", "command timeout / exit 124", "commandrun"]
timestamp: 2026-08-30T17:01:09.822989+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

A terminal probe was run to locate the basic-memory CLI, Python module, environment configuration, and any sqlite data files. The CLI is installed as a standalone executable but not as a system Python package, and the filesystem-wide search timed out without returning results, so the sqlite data location remains undiscovered.

## Facts
- basic-memory CLI exists at /Users/davec/.local/bin/basic-memory (executable on PATH)
- uvx is available at /Users/davec/.pyenv/shims/uvx
- basic_memory is not importable from system python3 (no python module in system py)
- No basic-memory related env vars visible except OLDPWD=/Users/davec/.startup/basic-memory; BMS_HOME not set in this shell
- find /Users/davec/Library -iname '*basicmemory*' produced no output before the command timed out at 180s (exit 124)

## Concepts
- basic-memory CLI
- sqlite data location
- python module import check
- command timeout / exit 124

## Files
- `/Users/davec/.local/bin/basic-memory`
- `/Users/davec/.startup/basic-memory`

_Importance: 4 · Confidence: 1_
