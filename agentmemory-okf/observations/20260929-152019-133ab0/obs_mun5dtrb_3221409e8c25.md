---
type: CommandRun
title: Hermes launcher probe failed on missing ruamel.yaml
description: Probe of _module_hermes_argv launcher fallback under isolated Python 3.14
resource: agentmemory://observation/obs_mun5dtrb_3221409e8c25
tags: ["Python imports", "ModuleNotFoundError", "ruamel.yaml dependency", "Hermes CLI", "kanban_db_dispatch", "launcher fallback", "isolated Python mode", "subprocess version check", "commandrun"]
timestamp: 2026-09-29T20:47:25.412179+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 6
confidence: 1
---
# Summary

A terminal probe tried to validate the Hermes CLI launcher fallback by importing kanban_db_dispatch and executing its generated argument vector with --version. The probe aborted during imports because ruamel.yaml is missing from the Hermes environment, leaving the launcher behavior unverified. The pipeline masked the failure by reporting exit_code 0 despite the import error.

## Facts
- Created /tmp/hermes_probe_test.py to import hermes_cli.kanban_db_dispatch and test that _module_hermes_argv() does not return the bare argv [sys.executable, "-m", "hermes_cli.main"].
- The probe then ran the generated argv with --version and expected return code 0 and successful launcher output.
- It was executed with /Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3 -I /tmp/hermes_probe_test.py.
- The import failed before the launcher assertions: /Users/davec/.hermes/hermes-agent/utils.py line 17 imports hermes_yaml as yaml, and /Users/davec/.hermes/hermes-agent/hermes_yaml.py line 10 does from ruamel.yaml import YAML.
- Python raised ModuleNotFoundError: No module named 'ruamel', so the launcher fallback and --version behavior were not verified.
- The command output was piped through tail -n 6, and the reported exit_code was 0 even though the underlying Python import failed.

## Concepts
- Python imports
- ModuleNotFoundError
- ruamel.yaml dependency
- Hermes CLI
- kanban_db_dispatch
- launcher fallback
- isolated Python mode
- subprocess version check

## Files
- `/tmp/hermes_probe_test.py`
- `/Users/davec/.hermes/hermes-agent/utils.py`
- `/Users/davec/.hermes/hermes-agent/hermes_yaml.py`

_Importance: 6 · Confidence: 1_
