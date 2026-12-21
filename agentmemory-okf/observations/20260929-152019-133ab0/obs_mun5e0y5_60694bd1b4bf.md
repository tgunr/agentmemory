---
type: CommandRun
title: Verified Hermes launcher fallback via kanban_db_dispatch probe
description: Test script confirms _module_hermes_argv produces a runpy bootstrap instead of a bare -m invocation
resource: agentmemory://observation/obs_mun5e0y5_60694bd1b4bf
tags: ["launcher fallback", "runpy.run_module", "isolated mode -I", "Hermes CLI bootstrap", "kanban_db_dispatch", "PYTHONHOME/PYTHONPATH sanitization", "commandrun"]
timestamp: 2026-09-29T20:47:34.730306+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

A probe verified that the Hermes CLI launcher fallback generates a runpy-based bootstrap command rather than a plain -m invocation. Executing that command with --version succeeded with exit code 0 and printed the expected version and install directory, confirming the launcher path works correctly.

## Facts
- Created /tmp/hermes_probe_test3.py, which imports hermes_bootstrap and calls kbd._module_hermes_argv() from hermes_cli.kanban_db_dispatch, then executes argv + ["--version"].
- Asserted argv != [sys.executable, "-m", "hermes_cli.main"], confirming the launcher fallback is not a bare -m invocation.
- argv[0] resolved to /Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3.
- argv[-1] is inline bootstrap code: pops PYTHONHOME, PYTHONPATH, VIRTUAL_ENV; inserts /Users/davec/.hermes/hermes-agent into sys.path; sets HERMES_HOME via hermes_constants.get_default_hermes_root(); imports hermes_bootstrap; then runpy.run_module('hermes_cli.main', run_name='__main__', alter_sys=True).
- Running argv + ["--version"] returned exit code 0 and printed "Hermes Agent v0.21.5+3699.g09e6f93.dirty (2026.9.24) · upstream 7cadfaa6 · local 09e6f933 (+1 carried commit)".
- Reported install directory is /Users/davec/.hermes/; probe ran under isolated interpreter with -I and ended with "LAUNCHER-STYLE OK".

## Concepts
- launcher fallback
- runpy.run_module
- isolated mode -I
- Hermes CLI bootstrap
- kanban_db_dispatch
- PYTHONHOME/PYTHONPATH sanitization

## Files
- `/tmp/hermes_probe_test3.py`

_Importance: 4 · Confidence: 1_
