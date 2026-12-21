---
type: CommandRun
title: probe_c2_c3.py test suite: 26 passed, 2 failed
description: imgtagplus-fork project verification run
resource: agentmemory://observation/obs_muqj3jht_75db06eb6ab6
tags: ["test suite", "crash recovery", "sidecar files", "XMP metadata", "HTTP API", "tag axes", "spelling normalization", "commandrun"]
timestamp: 2026-10-02T05:34:38.703381+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

The probe_c2_c3.py test suite was run against the imgtagplus-fork project to verify tag management, crash recovery, and HTTP API behavior. 26 assertions passed, including sidecar integrity after crash, XMP preservation, and various HTTP error codes. Two tests failed: crash mid-write did not leave the original sidecar intact, and HTTP axis spelling normalization across 5 spellings did not work as expected.

## Facts
- Executed: PYTHONPATH=/Users/davec/Desktop/DXF/imgtagplus-fork .venv/bin/python probe_c2_c3.py
- Results: 26 passed, 2 FAILED, overall EXIT=1
- FAIL: crash mid-write left original sidecar intact
- FAIL: axis spellings normalise over HTTP (5 spellings)
- StarletteDeprecation and "from starlette" lines were filtered from output
- Covered tag reset, derived/unknown keys, crash recovery, XMP dc:subject, HTTP 400/404 responses

## Concepts
- test suite
- crash recovery
- sidecar files
- XMP metadata
- HTTP API
- tag axes
- spelling normalization

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c2_c3.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 5 · Confidence: 1_
