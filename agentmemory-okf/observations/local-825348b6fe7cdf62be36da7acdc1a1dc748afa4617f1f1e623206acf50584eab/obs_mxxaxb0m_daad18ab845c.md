---
type: CommandRun
title: Grep for printer usage in freefall server and brain loop
description: Searched Python source files for printer references excluding comments
resource: agentmemory://observation/obs_mxxaxb0m_daad18ab845c
tags: ["dependency injection", "printer callback pattern", "Python type hints", "commandrun"]
timestamp: 2026-12-21T13:19:21.094009+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal grep searched the freefall codebase for "printer" references in server and brain loop Python files. The results show printer is used as a callable parameter defaulting to a no-op lambda in session.py, and as a typed parameter in brain/loop.py that falls back to a Printer(clock) instance when not provided. This reveals how the codebase abstracts output printing with dependency injection.

## Facts
- Command: grep -rn "printer\b" src/freefall/server/*.py src/freefall/brain/loop.py | grep -v "^.*#" | head -20
- Found 3 matches across 2 files with exit code 0
- src/freefall/server/session.py:1006 uses printer=lambda _: None as default argument
- src/freefall/brain/loop.py:395 declares printer: Printer | Callable[[str], None] | None = None parameter
- src/freefall/brain/loop.py:465 assigns self.print = printer or Printer(clock)

## Concepts
- dependency injection
- printer callback pattern
- Python type hints

## Files
- `src/freefall/server/session.py`
- `src/freefall/brain/loop.py`

_Importance: 3 · Confidence: 1_
