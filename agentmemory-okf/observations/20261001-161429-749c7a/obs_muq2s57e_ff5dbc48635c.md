---
type: FileRead
title: Read taxonomy sidecar I/O and test setup from imgtagplus fork
description: inspected metadata.py sidecar functions and test_server_tagging.py header
resource: agentmemory://observation/obs_muq2s57e_ff5dbc48635c
tags: ["taxonomy sidecar", "atomic file write", "read-modify-write merge", "FastAPI TestClient", "fileread"]
timestamp: 2026-10-01T21:57:53.107841+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Inspected the taxonomy sidecar persistence layer in imgtagplus/metadata.py, confirming safe read and atomic write behavior, plus the pytest/FastAPI test harness header in tests/test_server_tagging.py. This establishes how image tag metadata is durably stored and tested.

## Facts
- read_tag_sidecar returns {} for missing, corrupt, or non-dict JSON sidecars with a warning log
- write_tag_sidecar performs atomic read-modify-write via tempfile.mkstemp + os.replace with merge=True default
- Owned sidecar keys include schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- test_server_tagging.py imports pytest, fastapi TestClient, threading, queue, and defines _ImmediateThread for test execution

## Concepts
- taxonomy sidecar
- atomic file write
- read-modify-write merge
- FastAPI TestClient

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
