---
type: FileRead
title: Read hermes_cli/_launchers.py source-install launcher module
description: Viewed first 120 lines via sed in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muo02n5r_c801aa531d1d
tags: ["source-install launchers", "store Python isolated mode", "hermes_bootstrap dependency leasing", "runtime command generation", "fileread"]
timestamp: 2026-09-30T11:06:31.739924+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 4
confidence: 1
---
# Summary

Read the first 120 lines of hermes_cli/_launchers.py to understand how source-install launchers are constructed. The module generates commands that run store Python in isolated mode, configure HERMES_HOME, and bootstrap dependencies via hermes_bootstrap at child start, keeping the launcher independent of any selected dependency generation.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/_launchers.py
- Module purpose: source-install launchers shared by setup, installers, and Windows repair
- Launchers execute store Python in isolated mode (-I flag), load hermes_bootstrap before entry point
- Windows uses distlib executables or command-file fallback; POSIX uses executable shell wrapper
- Key functions observed: _inline_string_literal, runtime_command, print_runtime_command, installation_command
- runtime_command builds an installation-bound command safe to persist across dependency GC; no selected generation or ambient PYTHONPATH captured
- Bootstrap pops PYTHONHOME, PYTHONPATH, VIRTUAL_ENV, inserts repo root into sys.path, sets HERMES_HOME, imports hermes_bootstrap, then runs entry via runpy.run_module or exec
- Imports store_root from pm.environments

## Concepts
- source-install launchers
- store Python isolated mode
- hermes_bootstrap dependency leasing
- runtime command generation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/_launchers.py`

_Importance: 4 · Confidence: 1_
