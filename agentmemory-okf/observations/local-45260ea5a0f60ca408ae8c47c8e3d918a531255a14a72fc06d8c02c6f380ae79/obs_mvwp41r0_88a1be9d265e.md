---
type: CommandRun
title: Search env var usage in home_io_guard test
description: Grepped tests/home_io_guard.py and pytest config files in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mvwp41r0_88a1be9d265e
tags: ["environment variables", "os.environ.get", "pytest configuration", "venv path detection", "home_io_guard", "commandrun"]
timestamp: 2026-10-31T17:49:19.433642+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

A terminal grep checked how the home IO guard test reads environment variables and whether it is wired into pytest configuration. The test references a PM generation venv layout and reads PATH from the environment, but no pytest config file references the guard or HERMES_TEST.

## Facts
- tests/home_io_guard.py line 16 documents the PM generation dir pattern (<installs>/<key>/{environments,test-environment}/<gen>).
- Lines 21 and 34 identify PM generation venvs by venv names "venv"/".venv" whose parent.parent.name is "environments" or "test-environment".
- Line 112 reads PATH via os.environ.get("PATH", "").
- No matches for home_io_guard or HERMES_TEST in pytest.ini, setup.cfg, pyproject.toml, or conftest.py.

## Concepts
- environment variables
- os.environ.get
- pytest configuration
- venv path detection
- home_io_guard

## Files
- `~/.hermes/hermes-agent/tests/home_io_guard.py`

_Importance: 3 · Confidence: 1_
