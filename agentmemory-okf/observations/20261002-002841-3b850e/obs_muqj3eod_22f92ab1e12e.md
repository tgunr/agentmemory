---
type: file_write
title: Wrote probe_c2_c3.py test suite for tag sidecar reset and persistence
description: /Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c2_c3.py
resource: agentmemory://observation/obs_muqj3eod_22f92ab1e12e
tags: ["FastAPI TestClient", "sidecar metadata persistence", "import resolution error", "混合形状删除列表", "file_write"]
timestamp: 2026-10-02T05:34:32.458694+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

A Python probe test file was created to validate tag sidecar behavior across deletion resets with mixed record shapes, persistence of derived and unknown keys through user edits, and HTTP-based validation. The file was written successfully and lint passes, but Pyright cannot resolve the imgtagplus package imports, indicating the package is not installed or on the Python path in this scratch environment.

## Facts
- 7585 bytes written to probe_c2_c3.py, verified=true, lint status ok
- Test covers Criterion 1: reset-deletion with mixed bare-string and canonical dict shapes in user_deletions list
- Test covers Criterion 2: persistence fidelity—derived_tags survive PUT user edits, unknown plugin keys survive rewrites, atomic write, XMP untouched
- Uses FastAPI TestClient against imgtagplus.server.app with helper PUT routes for /api/tags/{route}
- Pyright reports missing imports: imgtagplus.metadata and imgtagplus.server (lines 13, 20, 102)
- Temporary directory prefix c2_c3_; test image magic bytes ff d8 ff e0 followed by pixel padding

## Concepts
- FastAPI TestClient
- sidecar metadata persistence
- import resolution error
- 混合形状删除列表

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c2_c3.py`

_Importance: 5 · Confidence: 1_
