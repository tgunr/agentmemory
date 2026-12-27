---
type: CommandRun
title: Git diff shows _module_hermes_argv modified with argv cache and launcher fallback
description: Ran in /tmp/hermes-fixcheck; checked status and diff vs origin/main for kanban_db_dispatch.py
resource: agentmemory://observation/obs_munxqhnu_72ab0f820548
tags: ["git diff", "argv caching", "module import probe", "hermes launcher", "ModuleNotFoundError fallback", "commandrun"]
timestamp: 2026-09-30T10:01:05.512016+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The command inspected the cherry-picked tree to determine whether kanban half is still needed given upstream propagate. Git status shows two modified files, and the diff of hermes_cli/kanban_db_dispatch.py reveals that _module_hermes_argv was expanded from a one-liner to a cached, probe-guarded function that falls back to the installation-bound launcher argv when fresh `-m` children cannot import hermes_cli due to launcher path manipulation.

## Facts
- Modified files: gateway/run.py and hermes_cli/kanban_db_dispatch.py
- _module_hermes_argv() now caches result in _module_hermes_argv_cache global
- Added fallback: if default-path `python -m hermes_cli.main` child dies with ModuleNotFoundError (launcher-bound install via .hermes/bin/hermes), returns hermes_cli._launchers.runtime_command argv instead
- Probe uses importlib.util.find_spec plus subprocess.run([sys.executable, "-I", "-c", "import hermes_cli"], timeout=60) to distinguish site-packages from launcher sys.path insert

## Concepts
- git diff
- argv caching
- module import probe
- hermes launcher
- ModuleNotFoundError fallback

## Files
- `hermes_cli/kanban_db_dispatch.py`
- `gateway/run.py`

_Importance: 5 · Confidence: 1_
