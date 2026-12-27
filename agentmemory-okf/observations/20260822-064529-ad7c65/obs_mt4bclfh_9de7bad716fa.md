---
type: CommandRun
title: Located Hermes source files and pyc caches
description: Terminal search for methods_tools/run/cli bytecode plus source file listing
resource: agentmemory://observation/obs_mt4bclfh_9de7bad716fa
tags: ["Python bytecode cache", "__pycache__", "Hermes agent CLI", "gateway runtime", "terminal file search", "commandrun"]
timestamp: 2026-08-22T11:47:05.978988+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

A terminal check searched ~/.hermes for bytecode caches related to methods_tools, run, and cli, then listed three known source files. The first 10 matches were mostly standard-library or plugin pycache entries, with no methods_tools bytecode shown; the target source files exist under hermes-agent. This helps determine whether cached bytecode or source needs inspection.

## Facts
- Command ran in /Users/davec and searched ~/.hermes for methods_tools*.pyc, run*.pyc, and cli*.pyc matches, limited by head -10; stderr was suppressed.
- The 10 listed matches were mostly standard-library and plugin __pycache__ files, including /Users/davec/.hermes/hermes-agent/hermes_cli/__pycache__/cli_output.cpython-311.pyc, cli_output.cpython-313.pyc, and runtime_provider.cpython-311.pyc.
- No methods_tools*.pyc appeared in the truncated match list.
- The command also confirmed that /Users/davec/.hermes/hermes-agent/cli.py is 999932 bytes, /Users/davec/.hermes/hermes-agent/gateway/run.py is 1514779 bytes, and /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py is 101415 bytes, all listed with Aug 22 06:34 timestamp.
- Command exit code was 0.

## Concepts
- Python bytecode cache
- __pycache__
- Hermes agent CLI
- gateway runtime
- terminal file search

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/__pycache__/cli_output.cpython-311.pyc`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/__pycache__/cli_output.cpython-313.pyc`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/__pycache__/runtime_provider.cpython-311.pyc`

_Importance: 2 · Confidence: 1_
