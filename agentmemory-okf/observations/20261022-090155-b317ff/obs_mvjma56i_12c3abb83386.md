---
type: CommandRun
title: Verify pydantic_core install and native .so across two Python 3.14 venvs
description: Read-only inspection of site-packages for pydantic_core presence and version
resource: agentmemory://observation/obs_mvjma56i_12c3abb83386
tags: ["pydantic_core", "Python virtualenv site-packages", "native extension ABI (.so)", "Python 3.14", "dependency diagnostics", "wheel version inspection", "commandrun"]
timestamp: 2026-10-22T14:09:04.585849+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 3
confidence: 1
---
# Summary

The agent enumerated each venv's site-packages to confirm pydantic_core is installed consistently in both environments. Both are Python 3.14 and contain pydantic_core 2.46.4 with the matching darwin ABI wheel (_pydantic_core.cpython-314-darwin.so), so no ABI/version mismatch was found. This supports troubleshooting of pydantic imports in these environments.

## Facts
- Two venv environments inspected under ~/.hermes/installs/977a2b64e85cdb79/environments/: b5798a0a474946e98f59b9e145852aa8 and e38336c73d7e4f31a9d82fae8574653e
- Both use lib/python3.14/site-packages
- Both have pydantic_core installed at version 2.46.4 (dist-info: pydantic_core-2.46.4.dist-info)
- Native extension present in both: _pydantic_core.cpython-314-darwin.so
- Package contents include __init__.py, __pycache__, _pydantic_core.pyi, core_schema.py, py.typed
- Command exited with code 0; no errors

## Concepts
- pydantic_core
- Python virtualenv site-packages
- native extension ABI (.so)
- Python 3.14
- dependency diagnostics
- wheel version inspection

## Files
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/b5798a0a474946e98f59b9e145852aa8/venv/lib/python3.14/site-packages/pydantic_core`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/e38336c73d7e4f31a9d82fae8574653e/venv/lib/python3.14/site-packages/pydantic_core`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/b5798a0a474946e98f59b9e145852aa8/venv/lib/python3.14/site-packages/pydantic_core-2.46.4.dist-info`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/e38336c73d7e4f31a9d82fae8574653e/venv/lib/python3.14/site-packages/pydantic_core-2.46.4.dist-info`

_Importance: 3 · Confidence: 1_
