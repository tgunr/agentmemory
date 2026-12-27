---
type: CommandRun
title: Add check=False to subprocess.run in two files
description: Python execute_code patching gateway/run.py and kanban_db_dispatch.py
resource: agentmemory://observation/obs_mwgynxuz_0f8070be5944
tags: ["subprocess.run", "check=False error handling", "Python code patching", "commandrun"]
timestamp: 2026-11-14T22:12:07.582959+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A Python script modified two files by inserting `check=False` into a subprocess.run invocation that executes `import hermes_cli` with a 60-second timeout. This prevents CalledProcessError exceptions when the child process exits non-zero, letting callers handle failures manually instead of crashing.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/gateway/run.py
- Patched /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Added `check=False,` parameter to a subprocess.run call with timeout=60 running `import hermes_cli`
- Both patches applied successfully, exit code 0

## Concepts
- subprocess.run
- check=False error handling
- Python code patching

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
