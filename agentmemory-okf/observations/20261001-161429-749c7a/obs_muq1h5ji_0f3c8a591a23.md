---
type: CommandRun
title: Sandbox restrictions removed from imgtagplus server.py
description: Terminal git diff inspection in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muq1h5ji_0f3c8a591a23
tags: ["filesystem sandbox", "path traversal", "FastAPI HTTPException", "DXF SVG rasterization", "commandrun"]
timestamp: 2026-10-01T21:21:20.716114+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 7
confidence: 1
---
# Summary

A terminal inspection of the imgtagplus-fork repository revealed that filesystem sandbox enforcement was stripped from server.py, removing path traversal protection and defaulting browse access to the user's home directory. This security-relevant change is part of a large feature diff spanning tags, metadata, CLI, documentation, and tests, alongside recent work on DXF/SVG vector tagging.

## Facts
- FFSA_ENABLED env var, SANDBOX_ROOT path, and _assert_sandbox() function were deleted from imgtagplus/server.py
- browse_directory now defaults to Path.home() instead of the sandbox root directory
- The sandbox path traversal check was removed from browse_directory, and the "sandbox" response field is hardcoded to False
- git diff --stat shows 17 files changed with 727 insertions and 407 deletions across server.py, tags.py (+460), metadata.py (+196), cli.py (-100), docs, and tests
- Recent commits include vector tagging for SVG/DXF via rasterization and a CNC/laser category taxonomy design

## Concepts
- filesystem sandbox
- path traversal
- FastAPI HTTPException
- DXF SVG rasterization

## Files
- `imgtagplus/server.py`
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`
- `imgtagplus/cli.py`

_Importance: 7 · Confidence: 1_
