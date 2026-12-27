---
type: CommandRun
title: Taxonomy API probe executed successfully
description: Ran /tmp/probe_imgtag_api.py in imgtagplus-fork venv
resource: agentmemory://observation/obs_muqhr98s_567e80340a2d
tags: ["taxonomy API", "user overrides and deletions", "sidecar metadata persistence", "FastAPI test client", "commandrun"]
timestamp: 2026-10-02T04:57:05.928393+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Ran a probe script against the imgtagplus taxonomy API to verify CRUD behavior of user tags and overrides. All endpoints returned expected status codes, user-confirmed tags persisted across reread/delete/override cycles, and sidecar metadata keys were validated. A minor Starlette deprecation warning was emitted but did not affect results.

## Facts
- Command exited with code 0
- Taxonomy endpoint returns HTTP 200
- Five axes returned: process, geometry_kind, material_family, machine_context, output_intent
- User-confirmed tag POCKET_MILL persisted after reread and override/delete operations
- Sidecar keys include derived_tags, feedback_for_future_scans, file_hash, filename, schema_version, user_deletions, user_overrides, user_tags
- XMP sidecar does not exist (xmp_exists: false)
- StarletteDeprecationWarning: httpx with starlette.testclient is deprecated, install httpx2 instead

## Concepts
- taxonomy API
- user overrides and deletions
- sidecar metadata persistence
- FastAPI test client

## Files
- `/tmp/probe_imgtag_api.py`
- `/tmp/probe_out.txt`
- `/tmp/probe_err.txt`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 5 · Confidence: 1_
