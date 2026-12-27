---
type: file_write
title: Created exact-gate import probe script
description: Diagnoses yaml vs run_agent.AIAgent import failures across three Python environments.
resource: agentmemory://observation/obs_muuv6s69_2ac120be02f1
tags: ["Python import diagnostics", "subprocess environment and PYTHONPATH", "traceback capture", "virtualenv interpreter testing", "gate script execution", "file_write"]
timestamp: 2026-10-05T06:24:10.002139+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The probe was created after prior script-file tests only covered importing yaml, while the failing -c case also imported run_agent. It runs the exact gate script as a file per interpreter with controlled environments so the two imports can be isolated and their tracebacks compared. This should identify which import fails and under which interpreter or PYTHONPATH/cwd setup.

## Facts
- Wrote /tmp/hermes-exact-gate-probe.py (3544 bytes, verified, lint ok) and resolved it to /private/tmp/hermes-exact-gate-probe.py.
- Script writes a gate script to /tmp/hermes-exact-gate.py that imports yaml and from run_agent import AIAgent in separate try/except blocks and prints JSON with versions, executables, prefixes, sys.path[0], and tracebacks.
- Tests three interpreters: /Users/davec/.venv/bin/python3 as venv313, /Users/davec/.hermes/hermes-agent/venv/bin/python3 as agentvenv311, and /Users/davec/hermes-webui/.venv/bin/python3 as webuivenv311.
- Runs each interpreter with three environment/cwd variants: with-agentdir using PYTHONPATH=/Users/davec/.hermes/hermes-agent in /tmp, no-agentdir without agent dir in /tmp, and repo-cwd using agent PYTHONPATH in /Users/davec/hermes-webui.
- Captures return codes, stdout JSON, stderr tails, and per-import tracebacks; writes results to /tmp/hermes-exact-gate-result.json unless PROBE_OUT is set.
- Purpose is to determine whether the failing bootstrap gate is caused by the yaml import or the run_agent.AIAgent import when run as a script file.

## Concepts
- Python import diagnostics
- subprocess environment and PYTHONPATH
- traceback capture
- virtualenv interpreter testing
- gate script execution

## Files
- `/tmp/hermes-exact-gate-probe.py`
- `/private/tmp/hermes-exact-gate-probe.py`
- `/tmp/hermes-exact-gate.py`
- `/tmp/hermes-exact-gate-result.json`

_Importance: 5 · Confidence: 1_
