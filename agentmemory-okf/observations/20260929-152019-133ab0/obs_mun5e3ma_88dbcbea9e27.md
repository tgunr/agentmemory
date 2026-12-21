---
type: CommandRun
title: Probe failed for isolated hermes_cli import
description: Diagnostic script for site-packages-style editable install of hermes_cli
resource: agentmemory://observation/obs_mun5e3ma_88dbcbea9e27
tags: ["Python isolated mode (-I)", "editable install", "sys.path", "hermes_cli", "kanban_db_dispatch", "subprocess probing", "pytest", "commandrun"]
timestamp: 2026-09-29T20:47:38.171332+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 2
confidence: 1
---
# Summary

A diagnostic script probed whether the selected Python can import hermes_cli under isolated mode (-I). The probe failed, so the script skipped the editable-install sys.path insertion and kanban_db_dispatch argv assertion, printing a fallback note that the site-packages case is covered by pytest. Exit code 0, but this run produced no actual assertion result for the bare -m invocation.

## Facts
- Ran /tmp/hermes_probe_test4.py with /Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3; exit code 0.
- The script's isolated-mode probe used subprocess [sys.executable, "-I", "-c", "import hermes_cli"] and returned nonzero, printing "default-path importable: False".
- Because the import failed, it did not insert /Users/davec/.hermes/hermes-agent, import hermes_cli.kanban_db_dispatch, call _module_hermes_argv(), or assert argv == [sys.executable, "-m", "hermes_cli.main"].
- It printed the fallback note that this interpreter cannot import hermes_cli by default path and that the site-packages case is covered by pytest.

## Concepts
- Python isolated mode (-I)
- editable install
- sys.path
- hermes_cli
- kanban_db_dispatch
- subprocess probing
- pytest

## Files
- `/tmp/hermes_probe_test4.py`

_Importance: 2 · Confidence: 1_
