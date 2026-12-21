---
type: CommandRun
title: Inspect Hermes processes and pydantic_core installs on macOS host
description: Diagnostic check of running Hermes Pythons vs. pydantic_core binary availability
resource: agentmemory://observation/obs_mvjm8c60_868cd59aaf80
tags: ["Hermes process diagnosis", "pydantic_core native extension", "Python virtualenv mismatch", "进程诊断", "site-packages", "commandrun"]
timestamp: 2026-10-22T14:07:40.336484+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 4
confidence: 1
---
# Summary

The diagnostic enumerated Hermes-related processes and confirmed agents run on a Python 3.14.7 toolchain, while pydantic_core is only present in a Python 3.11 virtualenv (hermes-agent/.venv). This points to a potential native-extension/interpreter mismatch if the Python 3.14 processes expect pydantic_core, and shows no compiled _pydantic_core .so was listed in the discovered site-packages.

## Facts
- Multiple Hermes processes are running under /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 (PIDs 1452, 1660, 32727, 34007).
- A hermes_kernel_runner.py process (PID 6549) runs from /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes_kernel_efmckml5/.
- Other running services: git-auto-commit.py via /Users/davec/.venvs/git-auto-commit/bin/python3 (PID 8665), KiloUsageBar (PID 8711), watch_and_clean.sh skill scripts (PIDs 8707, 9434), and fswatch -r (PID 26083).
- pydantic_core is installed only at /Users/davec/.hermes/hermes-agent/.venv/lib/python3.11/site-packages/pydantic_core (listed twice in output).
- No pydantic_core directory was found for the Python 3.14.7 toolchain used by the running Hermes processes.
- The final per-directory binary listing (_pydantic_core*.so check) produced no entries.
- Command exit code was 0 with no error.

## Concepts
- Hermes process diagnosis
- pydantic_core native extension
- Python virtualenv mismatch
- 进程诊断
- site-packages

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/lib/python3.11/site-packages/pydantic_core`
- `/Users/davec/.hermes/scripts/git-auto-commit.py`
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`
- `/Users/davec/.hermes/scripts/KiloUsageBar`

_Importance: 4 · Confidence: 1_
