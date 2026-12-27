---
type: CommandRun
title: add_llamacpp_provider.py added providers then crashed with NameError
description: Ran in /tmp with PYTHONPATH unset
resource: agentmemory://observation/obs_msaxt6bh_62d030ed3063
tags: ["Python script execution", "NameError", "provider configuration", "commandrun"]
timestamp: 2026-08-01T22:22:45.817298+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The Python script add_llamacpp_provider.py successfully registered a llamacpp provider across eight configuration targets before failing with a NameError on an undefined variable 'PY' at line 49, causing a non-zero exit code despite partial success.

## Facts
- Script wrote "[added] ...: llamacpp provider written" for eight targets: default, personal, develop, cc, ollama, ranch, shop, pveroot
- Script printed "done" then crashed with Traceback at line 49
- Error: NameError: name 'PY' is not defined
- Exit code was 1
- Script path from traceback: /private/tmp/add_llamacpp_provider.py

## Concepts
- Python script execution
- NameError
- provider configuration

## Files
- `/private/tmp/add_llamacpp_provider.py`

_Importance: 5 · Confidence: 1_
