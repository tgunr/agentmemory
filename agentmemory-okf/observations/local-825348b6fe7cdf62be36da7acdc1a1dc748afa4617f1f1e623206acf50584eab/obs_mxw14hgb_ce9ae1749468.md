---
type: CommandRun
title: Ruff unavailable but configured in pyproject.toml
description: pytest baseline progressing; ruff binary missing in project venv
resource: agentmemory://observation/obs_mxw14hgb_ce9ae1749468
tags: ["pytest", "ruff linter", "pyproject.toml configuration", "Python linting", "commandrun"]
timestamp: 2026-12-20T15:57:13.691273+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command checked the tail of a pytest baseline log and verified ruff availability and configuration in the freefall project. pytest was progressing through execution (23-27%), ruff is not installed on the system or in the virtual environment, but pyproject.toml configures ruff with line-length 120 targeting Python 3.11 and defines a lint section.

## Facts
- pytest baseline tail showed progress dots at 23%, 25%, 27% from /tmp/ff-pytest-baseline.log
- ruff binary not found in PATH or /Users/davec/Work/freefall/.venv/bin/ruff ("no ruff")
- pyproject.toml contains [tool.ruff] with line-length = 120 and target-version = "py311"
- pyproject.toml contains [tool.ruff.lint] section
- command executed in /Users/davec/Work/freefall with exit_code 0

## Concepts
- pytest
- ruff linter
- pyproject.toml configuration
- Python linting

## Files
- `/tmp/ff-pytest-baseline.log`
- `/Users/davec/Work/freefall/pyproject.toml`

_Importance: 5 · Confidence: 1_
