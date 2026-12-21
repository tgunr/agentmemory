---
type: CommandRun
title: Hermes launcher probe failed on missing bootstrap attribute
description: Terminal probe of hermes_cli launcher and kanban_db_dispatch
resource: agentmemory://observation/obs_mun5dwiq_375fe266a8ed
tags: ["hermes_cli launcher", "Python import debugging", "module attribute error", "kanban_db_dispatch", "subprocess version probe", "piped exit code masking", "commandrun"]
timestamp: 2026-09-29T20:47:28.991298+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

A terminal probe checked the hermes_cli module origin and attempted to exercise the kanban_db_dispatch launcher fallback. It failed early because hermes_bootstrap had no bootstrap attribute, so the launcher argv and subprocess --version assertions were never reached. The command was piped through tail, making the reported exit code 0 unreliable; rerunning without the pipe is required.

## Facts
- Probe script /tmp/hermes_probe_test2.py was created and run with /Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3 -I.
- The script inserted /Users/davec/.hermes/hermes-agent into sys.path before importing hermes_cli and hermes_bootstrap.
- importlib.util.find_spec('hermes_cli') returned origin /Users/davec/.hermes/hermes-agent/hermes_cli/__init__.py.
- Importing hermes_bootstrap and calling bootstrap() raised AttributeError: module 'hermes_bootstrap' has no attribute 'bootstrap' at script line 7.
- The failure occurred before kanban_db_dispatch._module_hermes_argv and the subprocess --version launcher checks, so the launcher fallback was not verified.
- Piping through tail -n 8 made the reported exit_code 0 refer to the last pipeline command rather than reliably reflecting the Python probe; the hint says to treat the run as failed until rerun without the pipe.

## Concepts
- hermes_cli launcher
- Python import debugging
- module attribute error
- kanban_db_dispatch
- subprocess version probe
- piped exit code masking

## Files
- `/tmp/hermes_probe_test2.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/__init__.py`

_Importance: 4 · Confidence: 1_
