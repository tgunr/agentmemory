---
type: file_edit
title: Removed FFSA sandbox logic from directory listing endpoint
description: imgtagplus/server.py patch removed FFSA_ENABLED and SANDBOX_ROOT references
resource: agentmemory://observation/obs_muptw7mh_2165aeaa80cb
tags: ["sandbox mode removal", "FFSA feature flag", "path traversal restriction", "directory listing endpoint", "file_edit"]
timestamp: 2026-10-01T17:49:06.326639+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 7
confidence: 1
---
# Summary

A patch to server.py removed the FFSA sandbox feature from the directory listing endpoint. The endpoint previously defaulted to either the user home or SANDBOX_ROOT based on the FFSA_ENABLED flag, validated that accessed paths were within the sandbox, and returned a sandbox boolean. Now it always defaults to Path.home(), performs no sandbox boundary check, and returns sandbox: False, effectively disabling sandbox mode entirely.

## Facts
- Removed conditional default path logic: always uses Path.home() instead of Path.home() if FFSA_ENABLED else SANDBOX_ROOT
- Deleted sandbox path containment check that raised HTTPException 403 for paths outside SANDBOX_ROOT
- Simplified parent directory ("..") inclusion condition to compare against Path.home() only
- Changed response field "sandbox" from not FFSA_ENABLED to hardcoded False
- All references to FFSA_ENABLED and SANDBOX_ROOT removed from this code block
- Patch applied successfully with lint status ok

## Concepts
- sandbox mode removal
- FFSA feature flag
- path traversal restriction
- directory listing endpoint

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 7 · Confidence: 1_
