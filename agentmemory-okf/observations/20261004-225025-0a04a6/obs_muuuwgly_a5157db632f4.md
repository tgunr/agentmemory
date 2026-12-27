---
type: file_edit
title: Replace inline Python probe with temp script file
description: bootstrap.py dependency gate now runs a written probe script, but tempfile is undefined
resource: agentmemory://observation/obs_muuuwgly_a5157db632f4
tags: ["Python subprocess", "dependency probe", "bootstrap startup", "Pyright undefined variable", "tempfile", "file_edit"]
timestamp: 2026-10-05T06:16:08.468229+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 6
confidence: 1
---
# Summary

The dependency probe in bootstrap.py was changed to execute a real temporary script file instead of an inline `python -c` payload. The edit succeeded and lint passed, but static analysis found that `tempfile` is not imported or otherwise defined, so the new code currently has an undefined-name error.

## Facts
- Patched /Users/davec/hermes-webui/bootstrap.py
- Replaced `subprocess.run([python_exe, "-c", script], ...)` with writing `script` to `probe.py` in a `tempfile.TemporaryDirectory` and executing that file
- Added comment explaining launch environments may rewrite inline `-c` payloads and inject agent dir
- Lint status: ok
- Pyright reports `tempfile` is not defined at line 274, column 10

## Concepts
- Python subprocess
- dependency probe
- bootstrap startup
- Pyright undefined variable
- tempfile

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 6 · Confidence: 1_
