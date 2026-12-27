---
type: FileRead
title: Read scheduler_script.py: script path validation and argv resolution
description: cron/scheduler_script.py lines 240+
resource: agentmemory://observation/obs_mtoiowxh_3b5adcceb0ba
tags: ["path traversal guard", "script sandboxing", "Windows venv bootstrap", "interpreter dispatch", "fileread"]
timestamp: 2026-09-05T15:08:01.585572+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

Inspected the cron scheduler's script execution helpers. _resolve_script_path enforces strict confinement of job scripts to HERMES_HOME/scripts/ with NUL, traversal, and symlink guards, while _script_argv dispatches interpreters by extension without honouring shebangs. Windows venv handling bootstraps site-packages via a Python -c one-liner.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cron/scheduler_script.py
- Windows venv bootstrap uses site.addsitedir on site-packages with .pth processing; warns and skips if missing
- _resolve_script_path validates script paths must resolve inside HERMES_HOME/scripts/ (relative, absolute, ~ all checked)
- NUL bytes rejected eagerly via str(script_path) check before Path operations
- Path traversal, absolute-path injection, and symlink escape guarded by relative_to(scripts_dir_resolved)
- Script must exist and be a file; otherwise returns error string
- _script_argv selects interpreter by extension: .sh/.bash → bash (via shutil.which), else sys.executable with Windows uv-venv .pth bootstrap
- Shebang is deliberately not honoured for auditable surface

## Concepts
- path traversal guard
- script sandboxing
- Windows venv bootstrap
- interpreter dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_script.py`

_Importance: 4 · Confidence: 1_
