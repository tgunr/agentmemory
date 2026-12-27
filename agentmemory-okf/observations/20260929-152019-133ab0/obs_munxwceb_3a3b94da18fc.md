---
type: CommandRun
title: Git commit: gateway/kanban launcher argv fallback fix
description: Commit bc215b080f in /tmp/hermes-fixcheck
resource: agentmemory://observation/obs_munxwceb_3a3b94da18fc
tags: ["git commit", "Python sys.path", "ModuleNotFoundError", "hermes launcher runtime_command", "process re-exec", "commandrun"]
timestamp: 2026-09-30T10:05:38.624848+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

A git commit was created fixing source installs where the .hermes/bin/hermes launcher inserts the repo root into sys.path in-process, but a fresh python -m hermes_cli.main child process dies with ModuleNotFoundError before doing any work. The fix probes the interpreter's default import path and falls back to launcher-form argv that re-applies the path insert and bootstrap via hermes_cli._launchers.runtime_command. Two files were modified with 61 insertions and 4 deletions; the commit succeeded with exit code 0.

## Facts
- Commit bc215b080f created: fix(gateway,kanban): fall back to the installation-bound launcher argv
- 2 files changed, 61 insertions(+), 4 deletions(-), exit code 0
- Fixes ModuleNotFoundError when fresh `python -m hermes_cli.main` child cannot re-derive repo root path set by .hermes/bin/hermes launcher
- Probes interpreter default path via `python -I -c "import hermes_cli"` (cached per process); on failure returns hermes_cli._launchers.runtime_command(install_root) argv
- gateway/run.py::_resolve_hermes_bin gets same guard for /update and /restart re-exec, not covered by kanban-side PYTHONPATH propagation (7e3b34ca84, #122299)
- Composes with _propagate_module_import_root which only acts on ["-m", "hermes_cli.main"] argv
- Previous commit: f42f579cf8 (Merge PR #128011)

## Concepts
- git commit
- Python sys.path
- ModuleNotFoundError
- hermes launcher runtime_command
- process re-exec

## Files
- `/tmp/hermes-fixcheck`

_Importance: 5 · Confidence: 1_
