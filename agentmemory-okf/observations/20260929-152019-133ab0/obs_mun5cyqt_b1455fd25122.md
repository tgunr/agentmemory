---
type: file_edit
title: Guard _module_hermes_argv against source-install ModuleNotFoundError
description: Patch to kanban_db_dispatch.py adds find_spec probe and launcher fallback
resource: agentmemory://observation/obs_mun5cyqt_b1455fd25122
tags: ["importlib.util.find_spec", "module resolution", "subprocess probe", "launcher fallback", "ModuleNotFoundError", "console scripts", "sys.path bootstrap", "file_edit"]
timestamp: 2026-09-29T20:46:45.217004+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 7
confidence: 1
---
# Summary

Source installations launched via .hermes/bin/hermes work in-process but fail when respawned as a fresh `python -m hermes_cli.main` child with ModuleNotFoundError. The patch detects this via find_spec and an isolated-mode import probe, and falls back to the installation-bound launcher argv from hermes_cli._launchers.runtime_command, which re-applies the sys.path insert and bootstrap.

## Facts
- Patched function _module_hermes_argv in /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Old behavior returned [sys.executable, "-m", "hermes_cli.main"] unconditionally
- New logic uses importlib.util.find_spec("hermes_cli"); None spec or file-based origin keeps "-m hermes_cli.main"
- Non-file finder cases (repo-root sys.path insert, zipapp, frozen) trigger a subprocess probe: [sys.executable, "-I", "-c", "import hermes_cli"] with 30s timeout
- If probe returncode != 0, falls back to hermes_cli._launchers.runtime_command(install_root) where install_root = Path(__file__).resolve().parents[1]
- Any exception in the fallback reverts to [sys.executable, "-m", "hermes_cli.main"]
- Lint status ok; warning that the file was previously read with pagination
- No top-level "hermes" package exists; console script targets hermes_cli.main

## Concepts
- importlib.util.find_spec
- module resolution
- subprocess probe
- launcher fallback
- ModuleNotFoundError
- console scripts
- sys.path bootstrap

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `hermes_cli/_launchers.py`

_Importance: 7 · Confidence: 1_
