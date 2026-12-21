---
type: CommandRun
title: hermes CLI module execution fails: package has no __main__
description: Attempted to run hermes config help via python -m hermes
resource: agentmemory://observation/obs_mtbmpja0_3bdaa032e60e
tags: ["Python package __main__ module", "python -m module execution", "CLI entry point configuration", "hermes agent CLI", "commandrun"]
timestamp: 2026-08-27T14:39:28.726764+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

Attempted to inspect the hermes CLI config subcommand help by running python -m hermes config --help and python -m hermes config set --help from the project virtualenv. Both failed because the hermes package lacks a __main__ module, meaning it cannot be invoked via python -m. This indicates the hermes CLI entry point is not configured for module execution and must be invoked differently, likely via a console_scripts entry point or direct module path.

## Facts
- Command: /Users/davec/.hermes/hermes-agent/.venv/bin/python -m hermes config --help
- Error: No module named hermes.__main__; 'hermes' is a package and cannot be directly executed
- Same error occurs for hermes config set --help
- Exit code was 0 despite Python error due to shell pipeline
- Virtual environment path: /Users/davec/.hermes/hermes-agent/.venv/bin/python

## Concepts
- Python package __main__ module
- python -m module execution
- CLI entry point configuration
- hermes agent CLI

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`

_Importance: 4 · Confidence: 1_
