---
type: FileRead
title: Read _hermes_home.py: HERMES_HOME resolver shim for standalone skill scripts
description: Fallback get_hermes_home() contract for skill scripts running outside the Hermes process
resource: agentmemory://observation/obs_mtfzzfv5_784d8955a5bd
tags: ["HERMES_HOME environment variable", "fallback import shim", "skill scripts standalone execution", "path resolution", "hermes_constants", "grounded-citations skill", "fileread"]
timestamp: 2026-08-30T16:02:10.573409+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The agent read a small compatibility shim, _hermes_home.py, used by the grounded-citations skill's scripts. The module provides a get_hermes_home() contract that prefers the canonical hermes_constants implementation when importable but falls back to reading the HERMES_HOME environment variable (defaulting to ~/.hermes). This pattern keeps standalone skill scripts runnable outside the Hermes process in system Python, nix, or CI environments.

## Facts
- File is 23 lines, 836 bytes, not truncated.
- Module docstring: skill scripts may run outside the Hermes process (system Python, nix env, CI) where hermes_constants is not importable.
- Attempts `from hermes_constants import get_hermes_home as get_hermes_home` at import time.
- On ModuleNotFoundError or ImportError, defines a fallback get_hermes_home() returning Path.
- Fallback reads env var HERMES_HOME (stripped); defaults to Path.home() / ".hermes".
- When hermes_constants is available it is used directly so profile resolution and future enhancements are picked up automatically.
- Uses `from __future__ import annotations`; imports os and pathlib.Path.
- Located in skills/research/grounded-citations/scripts/.

## Concepts
- HERMES_HOME environment variable
- fallback import shim
- skill scripts standalone execution
- path resolution
- hermes_constants
- grounded-citations skill

## Files
- `/Users/davec/.hermes/hermes-agent/skills/research/grounded-citations/scripts/_hermes_home.py`

_Importance: 3 · Confidence: 1_
