---
type: CommandRun
title: pytest collection fails: imgtagplus module not found
description: Ran .venv/bin/pytest on test_converter.py and test_scanner.py in imgtagplus-fork
resource: agentmemory://observation/obs_mupwus2b_43bf3c7f317f
tags: ["Python packaging", "module import error", "pytest collection", "virtualenv", "commandrun"]
timestamp: 2026-10-01T19:11:58.351857+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Pytest was invoked on two test modules but collection was interrupted because neither test could import the imgtagplus package. Both test_converter.py and tests/test_scanner.py raise ModuleNotFoundError on import, indicating the package is not installed in the active .venv or not on the Python path. Tests must be run with the package installed (e.g., pip install -e .) or PYTHONPATH set.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Python 3.13.9, pytest 9.1.1, configfile: pyproject.toml, venv at .venv/bin/pytest
- 0 test items collected; 2 errors during collection
- tests/test_converter.py line 7: from imgtagplus import converter → ModuleNotFoundError: No module named 'imgtagplus'
- tests/test_scanner.py line 7: from imgtagplus.scanner import scan → ModuleNotFoundError: No module named 'imgtagplus'
- Root cause: imgtagplus package is not installed or not on PYTHONPATH in the active virtualenv

## Concepts
- Python packaging
- module import error
- pytest collection
- virtualenv

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_converter.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_scanner.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml`

_Importance: 5 · Confidence: 1_
