---
type: CommandRun
title: Python site-packages and venv site isolation audit
description: Shell scan of user site dirs, PYTHON* env vars, and venv pyvenv.cfg flags
resource: agentmemory://observation/obs_muurh5ux_1c92900bf5bf
tags: ["Python site-packages", "virtual environment venv include-system-site-packages", "PYTHONPATH / PYTHONSTARTUP environment variables", "commandrun"]
timestamp: 2026-10-05T04:40:15.846258+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

A shell audit inspected user Python site-packages directories across Python 3.11/3.13/3.14 and pyenv/Hermes toolchain installs, checked PYTHONSTARTUP/PYTHONPATH, and verified that three project venvs (.venv, hermes-agent, hermes-webui) all opt out of inheriting global site-packages. The command triggered a HIGH security scan flag for nested shell execution but was auto-approved and completed successfully.

## Facts
- Command was flagged by security scan (HIGH nested executable body) and auto-approved; exit code 0
- /Users/davec/Library/Python/3.13/lib/python/site-packages exists with 5 entries, includes distutils-precedence.pth (151 bytes, dated 2024-12-28)
- /Users/davec/Library/Python/3.11 and /Users/davec/Library/Python/3.14 site-packages directories do not exist
- /Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages exists with 2 entries
- /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/lib/python3.14/site-packages exists with 3 entries
- PYTHONSTARTUP and PYTHONPATH are both unset
- All three venvs have include-system-site-packages = false: /Users/davec/.venv/pyvenv.cfg, /Users/davec/.hermes/hermes-agent/venv/pyvenv.cfg, /Users/davec/hermes-webui/.venv/pyvenv.cfg

## Concepts
- Python site-packages
- virtual environment venv include-system-site-packages
- PYTHONPATH / PYTHONSTARTUP environment variables

## Files
- `/Users/davec/Library/Python/3.13/lib/python/site-packages`
- `/Users/davec/Library/Python/3.11/lib/python/site-packages`
- `/Users/davec/Library/Python/3.14/lib/python/site-packages`
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/lib/python3.14/site-packages`
- `/Users/davec/.venv/pyvenv.cfg`
- `/Users/davec/.hermes/hermes-agent/venv/pyvenv.cfg`
- `/Users/davec/hermes-webui/.venv/pyvenv.cfg`

_Importance: 4 · Confidence: 1_
