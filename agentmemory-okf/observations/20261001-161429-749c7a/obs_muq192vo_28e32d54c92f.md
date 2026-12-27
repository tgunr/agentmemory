---
type: Error
title: NameError: normalize_key undefined on imgtagplus.app import
description: Repository: /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muq192vo_28e32d54c92f
tags: ["NameError", "Python import", "module dependency", "error"]
timestamp: 2026-10-01T21:15:04.016973+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

A search for normalize_key across the imgtagplus package and tests (excluding tags.py) found no other references, and importing imgtagplus.app raises NameError at the _AXIS_LOOKUP dict comprehension. This indicates normalize_key is used in app.py but is neither defined nor imported there, breaking module import.

## Facts
- grep -rn "normalize_key" imgtagplus/ tests/ --include="*.py" | grep -v "tags.py" returned no matches
- `.venv/bin/python -c "import imgtagplus.app"` fails with NameError: name 'normalize_key' is not defined
- Failing line: `_AXIS_LOOKUP: dict[str, str] = {normalize_key(a): a for a in AXES}`
- Shell command exit code was 0 despite the Python import error

## Concepts
- NameError
- Python import
- module dependency

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
