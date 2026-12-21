---
type: CommandRun
title: Inspected Hermes CLI launcher resolution
description: Read gateway/run.py and kanban_db_dispatch.py launcher fallback logic
resource: agentmemory://observation/obs_mwgynu2w_e4467a814eab
tags: ["Python subprocess launcher resolution", "importlib.util.find_spec", "hermes_cli._launchers runtime_command fallback", "commandrun"]
timestamp: 2026-11-14T22:12:02.693049+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 2
confidence: 1
---
# Summary

The inspection focused on how the Hermes CLI launcher decides whether to run the installed hermes_cli module or fall back to a runtime command from hermes_cli._launchers. This matters for startup and subprocess invocation behavior when the package is importable versus when it is not.

## Facts
- Command read gateway/run.py lines 2905-2920 and hermes_cli/kanban_db_dispatch.py lines 2450-2465 from /Users/davec/.hermes/hermes-agent.
- Both paths check whether hermes_cli is importable via importlib.util.find_spec and run [sys.executable, "-I", "-c", "import hermes_cli"] with capture_output=True and timeout=60.
- If the probe succeeds, the command is [sys.executable, "-m", "hermes_cli.main"]; if it fails, code imports runtime_command from hermes_cli._launchers and computes an install root with Path(__file__).resolve().parents[1].
- In kanban_db_dispatch.py, module_argv starts as [sys.executable, "-m", "hermes_cli.main"] and is replaced with runtime_command(install_root) when the import probe returns nonzero.
- Command exited 0 with no error output.

## Concepts
- Python subprocess launcher resolution
- importlib.util.find_spec
- hermes_cli._launchers runtime_command fallback

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 2 · Confidence: 1_
