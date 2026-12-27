---
type: Error
title: Probe script fails: API returns list where dict expected for taxonomy axes
description: Ran /tmp/probe_imgtag_api.py in imgtagplus-fork venv (Python 3.13)
resource: agentmemory://observation/obs_muqhhtpr_9c427369770b
tags: ["API response shape mismatch", "Python AttributeError dict vs list", "FastAPI testclient", "error"]
timestamp: 2026-10-02T04:49:45.900803+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A probe script testing the imgtag API crashed because it expected taxonomy.axes to be a dict and called .keys() on it, but the API returned a list. The shell pipeline masked the real failure since exit_code 0 came from tail rather than the Python process. This reveals an API contract mismatch between the probe's assumptions and the actual response shape.

## Facts
- Command: .venv/bin/python /tmp/probe_imgtag_api.py from /Users/davec/Desktop/DXF/imgtagplus-fork
- Failure: AttributeError: 'list' object has no attribute 'keys' at probe_imgtag_api.py line 22
- Faulty line: axes = list(r.json()["taxonomy"]["axes"].keys()) if r.status_code == 200 else []
- API response key taxonomy["axes"] is a list, but the script assumed it was a dict
- Reported exit_code 0 is from tail pipeline, not the Python script; actual run failed
- StarletteDeprecationWarning: httpx with starlette.testclient is deprecated, install httpx2 instead

## Concepts
- API response shape mismatch
- Python AttributeError dict vs list
- FastAPI testclient

## Files
- `/tmp/probe_imgtag_api.py`

_Importance: 5 · Confidence: 1_
