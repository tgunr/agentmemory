---
type: CommandRun
title: Create amazon-access venv and editable-install package on mini.local
description: Remote SSH setup of uv virtualenv with browser and test extras
resource: agentmemory://observation/obs_mxuuqbzf_6ac5b4ab834b
tags: ["Python virtual environment", "uv venv / uv pip install", "editable install", "Playwright", "pytest", "SSH remote execution", "CLI entry points", "commandrun"]
timestamp: 2026-12-19T20:10:29.547764+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

Set up the amazon-access project's Python environment on the remote host mini.local by creating a uv virtualenv and editable-installing the repo with the browser and test extras. The install succeeded and produced two CLI entry points, amazon-access and amazon-orders, confirming the package's dependencies (including Playwright and pytest) resolved correctly.

## Facts
- Executed over SSH to host mini.local with timeout 420s; exit_code 0, no error.
- Created virtual environment at ~/.venvs/amazon-access using /opt/homebrew/bin/uv venv; activation hint: source .venvs/amazon-access/bin/activate.
- Installed project editable: /opt/homebrew/bin/uv pip install --python ~/.venvs/amazon-access/bin/python -e "$HOME/.hermes/amazon-access-src/amazon-access[browser,test]".
- Installed bootstrap packages shown in tail-6: iniconfig==2.3.1, packaging==26.4, playwright==1.66.1, pluggy==1.7.0, pygments==2.21.0, pytest==9.2.0.
- Console scripts installed in ~/.venvs/amazon-access/bin include amazon-access and amazon-orders.
- Command used set -e so any failing step would abort the remote script.

## Concepts
- Python virtual environment
- uv venv / uv pip install
- editable install
- Playwright
- pytest
- SSH remote execution
- CLI entry points

## Files
- `~/.venvs/amazon-access`
- `$HOME/.hermes/amazon-access-src/amazon-access`
- `~/.venvs/amazon-access/bin/amazon-access`
- `~/.venvs/amazon-access/bin/amazon-orders`

_Importance: 4 · Confidence: 1_
