---
type: CommandRun
title: Read ruff_runner.py to inspect pinned ruff CC analysis
description: First 60 lines of scripts/code_health/ruff_runner.py
resource: agentmemory://observation/obs_mwhvn9sa_c14832b4f80d
tags: ["ruff", "cyclomatic complexity", "code health", "pyproject.toml dependency groups", "pinned tool versions", "uvx", "Python static analysis", "commandrun"]
timestamp: 2026-11-15T13:35:23.594946+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 2
confidence: 1
---
# Summary

The agent inspected the header of the code health runner that invokes ruff. The file centralizes ruff version pinning and output parsing for cyclomatic complexity and pattern hits, which matters for consistent local and CI analysis.

## Facts
- Command ran sed -n 1,60p on scripts/code_health/ruff_runner.py under /Users/davec/.hermes/hermes-agent.
- Module docstring says it runs the pinned ruff and splits output into per-function cyclomatic complexity and pattern hits.
- The ruff version pin lives in pyproject.toml dev dependency group, and a different local ruff is not used silently because rule behavior and CC counts drift between releases.
- pinned_version reads pyproject.toml with tomllib and expects a string spec starting with ruff== in dependency-groups.dev, raising RuntimeError if the pin is missing.
- resolve_ruff builds a command prefix from a matching installed ruff, otherwise falling back to uvx at the pinned version.
- RuffFile dataclass stores cc_by_line as a dict, hits as a list of tuples, and errors for files ruff cannot parse.
- The module defines _CC_MESSAGE to match complexity warning text with a numeric threshold and sets CHUNK to 400.
- Imports include json, re, shutil, subprocess, sys, tomllib, dataclasses, pathlib.Path, and RUFF_CODES from scripts.code_health.config.

## Concepts
- ruff
- cyclomatic complexity
- code health
- pyproject.toml dependency groups
- pinned tool versions
- uvx
- Python static analysis

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/code_health/ruff_runner.py`

_Importance: 2 · Confidence: 1_
