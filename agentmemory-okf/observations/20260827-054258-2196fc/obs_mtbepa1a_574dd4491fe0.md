---
type: CommandRun
title: Hermes shim exists but module not importable via pyenv Python
description: Diagnostic of hermes package location under pyenv 3.13.2
resource: agentmemory://observation/obs_mtbepa1a_574dd4491fe0
tags: ["pyenv", "Python package import", "ModuleNotFoundError", "hermes CLI shim", "commandrun"]
timestamp: 2026-08-27T10:55:19.777061+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

The diagnostic command located the hermes CLI shim under pyenv's 3.13.2 environment and identified its owning Python interpreter, but attempting to import the hermes Python module with that interpreter failed with ModuleNotFoundError. This indicates the hermes package is either not installed or not on sys.path for that pyenv Python, so /tmp/hermes_pkg.txt was not populated with a valid package directory.

## Facts
- hermes shim real path: /Users/davec/.pyenv/versions/3.13.2/bin/hermes
- Owning Python interpreter from shebang: /Users/davec/.pyenv/versions/3.13.2/bin/python3.13
- Importing hermes via that interpreter failed: ModuleNotFoundError: No module named 'hermes'
- Shell command exit code was 0 despite the Python import failure
- Target output file: /tmp/hermes_pkg.txt

## Concepts
- pyenv
- Python package import
- ModuleNotFoundError
- hermes CLI shim

## Files
- `/Users/davec/.pyenv/versions/3.13.2/bin/hermes`
- `/tmp/hermes_pkg.txt`

_Importance: 4 · Confidence: 1_
