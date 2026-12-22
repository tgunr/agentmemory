---
type: CommandRun
title: Created Python venvs and smoke-tested memory server imports
description: execute_code ran a shell script provisioning three uv virtualenvs with Python 3.13.2
resource: agentmemory://observation/obs_muqnhks7_23698e1b627f
tags: ["uv venv", "Python virtual environment", "smoke test", "dependency pinning", "pip check", "commandrun"]
timestamp: 2026-10-02T07:37:32.020916+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A shell script was executed to provision three Python virtual environments using uv and Python 3.13.2. The memory-server venv received pinned production dependencies and passed an import smoke test of the real app.main module along with the git-auto-commit help command, but pip check reported pip is missing in all three venvs. This matters because it validates the runtime environment for the memory server while surfacing a gap (no pip) for future package management.

## Facts
- Created three venvs under ~/.venvs/: memory-server, git-auto-commit, basic-memory-backfill using Python 3.13.2 at /Users/davec/.pyenv/versions/3.13.2/bin/python3
- Installed pinned deps into memory-server: uvicorn==0.35.0, fastapi==0.133.1, pydantic==2.13.4, SQLAlchemy==2.0.49, python-dotenv==1.2.2
- Smoke test: app.main imported OK from /Users/davec/.mcp/memory_server; dependency versions confirmed (uvicorn 0.35.0, fastapi 0.133.1, SQLAlchemy 2.0.49)
- Smoke test: git-auto-commit.py --help ran successfully from ~/.venvs/git-auto-commit
- pip check failed on all three venvs with "No module named pip" (pip not bootstrapped into these uv venvs)
- Script exit code was 0; total output 1129 bytes, duration 6.74s

## Concepts
- uv venv
- Python virtual environment
- smoke test
- dependency pinning
- pip check

## Files
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3`
- `~/.venvs/memory-server`
- `~/.venvs/git-auto-commit`
- `~/.venvs/basic-memory-backfill`
- `/Users/davec/.mcp/memory_server/app.main`
- `/Users/davec/.hermes/scripts/git-auto-commit.py`

_Importance: 5 · Confidence: 1_
