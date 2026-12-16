---
type: CommandRun
title: pytest failed due to FastAPI/Starlette compatibility error
description: Running test suite in imgtagplus directory
resource: agentmemory://observation/obs_muokqndm_fcc2a45e2b42
tags: ["FastAPI", "Starlette Router", "on_startup deprecation", "pytest error", "commandrun"]
timestamp: 2026-09-30T20:45:04.088445+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 7
confidence: 1
---
# Summary

Running the pytest suite revealed critical errors across all server-related tests. The failure is caused by using the deprecated 'on_startup' argument in a FastAPI/Router initialization, which is incompatible with the current installed version of Starlette/FastAPI.

## Facts
- TypeError: Router.__init__() got an unexpected keyword argument 'on_startup'
- Error occurs during FastAPI application initialization
- Multiple test files failing: test_server_browse.py, test_server_images.py, test_server_origin.py, test_server_tagging.py
- Python version: 3.13

## Concepts
- FastAPI
- Starlette Router
- on_startup deprecation
- pytest error

## Files
- `tests/test_server_browse.py`
- `tests/test_server_images.py`
- `tests/test_server_origin.py`
- `tests/test_server_tagging.py`

_Importance: 7 · Confidence: 1_
