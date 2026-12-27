---
type: CommandRun
title: Read canonical test runner script for hermes-agent
description: Executed head -40 on scripts/run_tests.sh via python subprocess
resource: agentmemory://observation/obs_muokl5rl_908747c242b3
tags: ["test runner", "pytest per-file isolation", "bash test script", "deterministic test environment", "commandrun"]
timestamp: 2026-09-30T20:40:47.982713+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The agent read the first 40 lines of the canonical test runner script for hermes-agent. This document describes how CI and local test runs are standardized: per-file pytest isolation, deterministic environment variables, and automatic forwarding of bare pytest flags. Understanding this script is essential for running or modifying tests in the hermes-agent codebase.

## Facts
- Script path: /Users/davec/.hermes/hermes-agent/scripts/run_tests.sh
- Script enforces per-file isolation via scripts/run_tests_parallel.py; each test file runs in its own python -m pytest subprocess
- No xdist, no shared workers, no module-level leakage between test files
- Sets TZ=UTC, LANG=C.UTF-8, PYTHONHASHSEED=0 for deterministic runs
- Blanks environment variables (belt-and-suspenders alongside conftest.py)
- Activates checkout's test environment when needed
- Supports positional test paths, bare pytest flags, -j/--jobs, --paths, --slice, --file-timeout options
- Script begins with set -euo pipefail and locates SCRIPT_DIR/REPO_ROOT

## Concepts
- test runner
- pytest per-file isolation
- bash test script
- deterministic test environment

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/run_tests.sh`

_Importance: 4 · Confidence: 1_
