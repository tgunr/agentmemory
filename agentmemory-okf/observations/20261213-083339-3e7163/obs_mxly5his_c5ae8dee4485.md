---
type: CommandRun
title: Diagnostic inspection of Hermes Python process 89641
description: Ran lsof, gui.log tail, and owner/503 grep via terminal hook
resource: agentmemory://observation/obs_mxly5his_c5ae8dee4485
tags: ["lsof process inspection", "Hermes runtime", "Python virtual environment", "SQLite WAL shared memory", "gui.log diagnostics", "commandrun"]
timestamp: 2026-12-13T14:36:19.828527+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 3
confidence: 1
---
# Summary

A diagnostic terminal command inspected Hermes-related process 89641 using lsof filtered for hermes/lock/sock, plus tail and grep on ~/.hermes/logs/gui.log for owner-unavailable and 503 errors. The lsof output confirms a Python 3.14 virtualenv process with aiohttp/psutil dependencies and an open SQLite state database shm file, suggesting the Hermes GUI/agent runtime was active. The log portions were truncated in the captured output.

## Facts
- Tool: terminal, call_function_2hl90a1boxju_1, task_id 20261213_083339_3e7163, duration 237ms, status ok, no error
- Process 89641 is python3.1 owned by user davec, running under /Users/davec/.hermes/
- Virtual environment at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/57800bb7cd754f2b8737c0ac6db225b5/venv/ with Python 3.14.9
- Loaded packages include aiohttp, charset_normalizer, multidict, yarl, ruamel_yaml, propcache, frozenlist, psutil, jiter, httptools
- Process has /Users/davec/.hermes/state.db-shm open (SQLite WAL shared-memory file)
- Command also tailed ~/.hermes/logs/gui.log and grepped for owner_unavailable, Exclusive maintenance, and 503 (output truncated)

## Concepts
- lsof process inspection
- Hermes runtime
- Python virtual environment
- SQLite WAL shared memory
- gui.log diagnostics

## Files
- `/Users/davec/.hermes/logs/gui.log`
- `/Users/davec/.hermes/state.db-shm`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/57800bb7cd754f2b8737c0ac6db225b5/venv/`

_Importance: 3 · Confidence: 1_
