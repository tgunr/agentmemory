---
type: CommandRun
title: Sandbox restrictions removed from imgtagplus server
description: git diff imgtagplus/server.py shows removal of FFSA sandbox enforcement
resource: agentmemory://observation/obs_muptwt7s_96f29c1e7f75
tags: ["sandbox path traversal protection", "FFSA feature flag", "imgtagplus", "commandrun"]
timestamp: 2026-10-01T17:49:34.307328+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 8
confidence: 1
---
# Summary

A git diff was run on imgtagplus/server.py revealing that sandbox restrictions have been stripped out. The FFSA feature flag, sandbox root path, _assert_sandbox guard, and all path-outside-sandbox checks were removed, allowing unrestricted filesystem browsing from the home directory. The frontend "sandbox" field is now hardcoded to False.

## Facts
- Removed FFSA_ENABLED environment variable check (IMGTAGPLUS_FFSA == "1")
- Removed SANDBOX_ROOT path definition and sandbox directory creation
- Deleted _assert_sandbox() function that rejected paths outside the sandbox
- browse_directory now always starts at Path.home() instead of sandbox root
- Removed sandbox path validation that returned HTTP 403 for paths outside sandbox
- Changed "sandbox" response field from "not FFSA_ENABLED" to hardcoded False
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- sandbox path traversal protection
- FFSA feature flag
- imgtagplus

## Files
- `imgtagplus/server.py`

_Importance: 8 · Confidence: 1_
