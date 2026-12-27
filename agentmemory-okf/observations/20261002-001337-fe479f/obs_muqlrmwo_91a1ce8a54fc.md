---
type: discovery
title: CLIP flat tags not mapped to taxonomy axes at scan time
description: E2E validation input from t_c971f783, 2026-10-02
resource: agentmemory://observation/obs_muqlrmwo_91a1ce8a54fc
tags: ["CLIP tag to taxonomy axis mapping", "derived_tags JSON sidecar persistence", "scan-time axis derivation", "discovery"]
timestamp: 2026-10-02T06:49:22.102061+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A kanban comment recorded E2E validation findings showing the scan pipeline writes raw CLIP tags to XMP but does not persist derived_tags to the JSON sidecar, causing /api/tags to return 0 axes. The make_derived_tag function exists in tags.py without a production call site, and the card "Create category tags for image files" is identified as the location for scan-time axis derivation. Implementing this will make the similar-asset feedback criterion testable across scans.

## Facts
- Scan pipeline writes XMP with raw CLIP tags (e.g., "flat lay") but never persists derived_tags into the JSON sidecar
- /api/tags returns 0 axes after a fresh scan because nothing maps CLIP flat tags to taxonomy axes at scan time
- make_derived_tag exists in tags.py but has no production call site
- Card "Create category tags for image files" is where scan-time axis derivation should be implemented
- Once implemented, similar-asset feedback criterion (matching feedback_for_future_scans by file_hash_pattern across scans) becomes empirically testable
- same-file feedback semantics already verified passing
- Test harness: /tmp/e2e_run.py and /tmp/e2e_fixtures.py; rebuild fixtures with .venv/bin/python /tmp/e2e_fixtures.py

## Concepts
- CLIP tag to taxonomy axis mapping
- derived_tags JSON sidecar persistence
- scan-time axis derivation

## Files
- `tags.py`
- `/tmp/e2e_run.py`
- `/tmp/e2e_fixtures.py`

_Importance: 5 · Confidence: 1_
