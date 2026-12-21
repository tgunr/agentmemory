---
type: CommandRun
title: ImgTagPlus taxonomy API probe tests passed
description: Ran probe_imgtag_api.py against imgtagplus-fork project; all taxonomy CRUD checks returned expected results
resource: agentmemory://observation/obs_muqhsbh7_133220b0c660
tags: ["taxonomy API CRUD", "FastAPI TestClient", "sidecar XMP metadata", "commandrun"]
timestamp: 2026-10-02T04:57:55.480570+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Executed a post-tool-call terminal command that changed into the imgtagplus-fork project directory, ran a Python probe API test script, parsed the JSON output, and printed key taxonomy test results. Every endpoint behaved as expected: clean GET returns 200 with empty body, missing returns 404, bad axis returns 400, user-confirmed taxonomy entries PUT/persist/override correctly, DELETE clears the entry, the sidecar carries derived data, and no XMP sidecar exists. A Starlette deprecation warning about httpx was emitted but did not affect results.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Command exited with code 0; all probe assertions passed
- taxonomy_status = 200; get_clean = [200, {}]; get_missing_404 = 404; bad_axis_400 = 400
- PUT user taxonomy entry POCKET_MILL / Pocket Mill with source user_confirmed persisted after reread and override
- DELETE returned [200, null]; sidecar_has_derived = true; xmp_exists = false
- StarletteDeprecationWarning: httpx with starlette.testclient is deprecated; install httpx2 instead

## Concepts
- taxonomy API CRUD
- FastAPI TestClient
- sidecar XMP metadata

## Files
- `/tmp/probe_imgtag_api.py`
- `/tmp/probe_out.txt`
- `/tmp/probe_err.txt`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/.venv/lib/python3.13/site-packages/fastapi/testclient.py`

_Importance: 5 · Confidence: 1_
