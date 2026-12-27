---
type: CommandRun
title: Grep maps write_tag_sidecar usage and derived-tag logic
description: Searched imgtagplus/ and tests/ for sidecar writes and axes/derive symbols
resource: agentmemory://observation/obs_muqkfvzl_ce09e1d50531
tags: ["sidecar writing", "derived tags", "tag commit/revert", "Python grep code search", "commandrun"]
timestamp: 2026-10-02T06:12:14.381998+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

A terminal grep mapped where write_tag_sidecar is used across the application and tests, confirming it is a core sidecar-writing function called from both server.py and app.py and heavily exercised in test_tag_crud.py. A second search for axes/derive symbols found that taxonomy.py is absent and that derived-tag handling resides in tags.py, including make_derived_tag and a DERIVED_CONFIDENCE_THRESHOLD gating mechanism.

## Facts
- write_tag_sidecar is imported and called in imgtagplus/server.py (lines 34, 376)
- write_tag_sidecar is imported and called in imgtagplus/app.py (lines 29, 126)
- write_tag_sidecar is exercised across many test functions in tests/test_tag_crud.py (lines 40-496)
- imgtagplus/taxonomy.py does not exist; grep returned "No such file or directory"
- imgtagplus/tags.py defines make_derived_tag(key, confidence) at line 311
- imgtagplus/tags.py references DERIVED_CONFIDENCE_THRESHOLD and a derived_tags parameter in tag validation/commit logic

## Concepts
- sidecar writing
- derived tags
- tag commit/revert
- Python grep code search

## Files
- `imgtagplus/server.py`
- `imgtagplus/app.py`
- `tests/test_tag_crud.py`
- `imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
