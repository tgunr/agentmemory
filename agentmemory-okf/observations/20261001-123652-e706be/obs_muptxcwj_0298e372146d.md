---
type: file_edit
title: Removed "sandbox" field from image listing response
description: Patch to /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muptxcwj_0298e372146d
tags: ["Python response dict", "feature flag FFSA_ENABLED", "API response schema change", "file_edit"]
timestamp: 2026-10-01T17:49:59.824653+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

A patch removed the "sandbox" response field from an image listing endpoint in server.py, which previously exposed the inverse of the FFSA_ENABLED feature flag. The edit applied cleanly and lint reported no issues.

## Facts
- Removed the key "sandbox" (value "not FFSA_ENABLED") from the response dictionary in server.py at line ~277, alongside "limit", "has_more", and "recursive".
- Patch succeeded with diff showing only the deletion of that single line; lint status is "ok" with no output.
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py

## Concepts
- Python response dict
- feature flag FFSA_ENABLED
- API response schema change

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
