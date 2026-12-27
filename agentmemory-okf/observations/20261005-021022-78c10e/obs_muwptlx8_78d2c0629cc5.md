---
type: CommandRun
title: Pytest test fails: fixture 'client' not found
description: test_api_image_renders_dxf_cyan_on_dark setup error in tests/test_server_images.py
resource: agentmemory://observation/obs_muwptlx8_78d2c0629cc5
tags: ["pytest fixtures", "FastAPI TestClient", "test setup error", "commandrun"]
timestamp: 2026-10-06T13:29:29.656451+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A pytest run for test_api_image_renders_dxf_cyan_on_dark failed during setup because the test requests a 'client' fixture that does not exist. The available fixtures list shows 'image_client' instead, suggesting the test should use that fixture or a 'client' fixture needs to be defined. A Starlette deprecation warning about httpx is also present.

## Facts
- Command: .venv/bin/python -m pytest tests/test_server_images.py::test_api_image_renders_dxf_cyan_on_dark -p no:cacheprovider
- Workdir: /Users/davec/Desktop/DXF/imgtagplus
- Error at setup of test_api_image_renders_dxf_cyan_on_dark, line 94: fixture 'client' not found
- Test signature uses (client, tmp_path) but 'client' fixture is not registered
- Available fixtures include 'image_client' and 'sample_image', but not 'client'
- StarletteDeprecationWarning: httpx with starlette.testclient is deprecated; install httpx2
- Exit code 0 (grep pipeline masked pytest failure)

## Concepts
- pytest fixtures
- FastAPI TestClient
- test setup error

## Files
- `tests/test_server_images.py`

_Importance: 5 · Confidence: 1_
