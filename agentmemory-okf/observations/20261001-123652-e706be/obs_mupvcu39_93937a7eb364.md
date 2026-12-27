---
type: Search
title: Search repo for sandbox/FFSA/full filesystem references
description: Repository-wide grep in imgtagplus-fork for sandbox, FFSA, and full filesystem terms
resource: agentmemory://observation/obs_mupvcu39_93937a7eb364
tags: ["sandbox restrictions", "/api/tag endpoint", "threshold/max_tags clamping", "IMGTAGPLUS_FFSA environment variable", "local-only safety", "CLI environment assertions", "search"]
timestamp: 2026-10-01T18:30:01.551165+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

A repository-wide grep found sandbox behavior documented in the changelog, server config, API docs, tests, and contributor guidance. It also surfaced a CLI test assertion around the IMGTAGPLUS_FFSA environment variable. These results indicate sandbox and local-only safety constraints are intentional project behavior, while the SymPy/Pygments matches are unrelated installed dependencies.

## Facts
- CHANGELOG.md:38 states /api/tag now enforces sandbox restrictions and clamps threshold/max_tags.
- imgtagplus/server.py:241 contains "sandbox": False.
- tests/test_server_browse.py:41 asserts result["sandbox"] is False.
- tests/test_cli.py:60 asserts "IMGTAGPLUS_FFSA" not in popen_calls[0]["env"].
- docs/API.md:163 shows "sandbox": false.
- CONTRIBUTING.md:41 says keep sandbox and local-only safety behavior intact unless a change intentionally revises the spec.
- imgtagplus.egg-info/top_level.txt:4 includes sandbox.
- SymPy and Pygments matches under .venv/lib/python3.13/site-packages/ are dependency noise, not project implementation.
- Search terms included sandbox, ffsa, and full.file.system; visible relevant hits centered on sandbox and IMGTAGPLUS_FFSA.

## Concepts
- sandbox restrictions
- /api/tag endpoint
- threshold/max_tags clamping
- IMGTAGPLUS_FFSA environment variable
- local-only safety
- CLI environment assertions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CHANGELOG.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CONTRIBUTING.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus.egg-info/top_level.txt`

_Importance: 3 · Confidence: 1_
