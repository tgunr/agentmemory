---
type: CommandRun
title: Inspect run_tests.sh activation logic
description: Python snippet printed lines 40-80 of run_tests.sh
resource: agentmemory://observation/obs_muokokmu_59a29a333937
tags: ["test environment activation", "pytest interpreter selection", "shell script activation", "commandrun"]
timestamp: 2026-09-30T20:43:27.219181+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The agent ran Python to print lines 40-80 of run_tests.sh, revealing how the test suite selects its Python interpreter. It prioritizes an activated isolated test environment via scripts/_activation.sh and REPO_ROOT/activate, validates freshness with hermes_activation_current, and falls back to HERMES_PYTHON only when pytest is importable, erroring if no suitable test interpreter exists.

## Facts
- Target file: /Users/davec/.hermes/hermes-agent/scripts/run_tests.sh
- Script sources scripts/_activation.sh and checks __HERMES_ACTIVATED for an active isolated test environment
- Falls back to HERMES_PYTHON only if that interpreter can import pytest
- Uses hermes_activation_current to detect stale activation after branch switch or lock edit
- After activation requires __HERMES_TEST_PYTHON interpreter with pytest, else exits with error
- A wrapped hermes binary may export HERMES_PYTHON to a release venv without pytest

## Concepts
- test environment activation
- pytest interpreter selection
- shell script activation

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/run_tests.sh`

_Importance: 4 · Confidence: 1_
