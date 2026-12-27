---
type: FileRead
title: Read probe_c4_c5.py test file for tag precedence and feedback criteria
description: POST tool call observation for read_file on scratch probe test
resource: agentmemory://observation/obs_muqj9gc8_018b7eed81f0
tags: ["four-level tag precedence", "tag override and feedback artifact", "FastAPI TestClient", "画像タグ優先順位", "fileread"]
timestamp: 2026-10-02T05:39:14.548921+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 3
confidence: 1
---
# Summary

Read a Python test probe file that validates Criterion 4 (four-level tag precedence over HTTP) and Criterion 5 (feedback artifact persistence and rescan behaviour) for the imgtagplus application. The test exercises derived, unvetted, override, and confirmed tag sources via FastAPI TestClient, and checks that below-threshold derived tags are suppressed and empty classifications return {}. This matters because it documents the expected precedence hierarchy and feedback clobber scenario for the tagging system.

## Facts
- File path: /Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c4_c5.py
- Tests Criterion 4: four-level precedence chain over HTTP (derived, user_unvetted, user_override, user_confirmed) plus below-threshold suppression
- Tests Criterion 5: feedback artifact populated after human edits; rescan honours it, including _refresh_scan_feedback clobber scenario
- Imports from imgtagplus.app: _refresh_scan_feedback; from imgtagplus.metadata: read_tag_sidecar, write_tag_sidecar; from imgtagplus.server: app
- Uses FastAPI TestClient to call /api/tags GET and /api/tags/{route} PUT endpoints
- Test creates temp JPEG files, writes sidecar derived tags, and verifies axis source and key values at each precedence level

## Concepts
- four-level tag precedence
- tag override and feedback artifact
- FastAPI TestClient
- 画像タグ優先順位

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c4_c5.py`

_Importance: 3 · Confidence: 1_
