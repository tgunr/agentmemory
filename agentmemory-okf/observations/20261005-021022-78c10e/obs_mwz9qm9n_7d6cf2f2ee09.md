---
type: CommandRun
title: Checked macOS extended attributes on .venv files
description: Ran xattr -l on .venv/.gitignore, .venv/pyvenv.cfg, and .venv/bin/python in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9qm9n_7d6cf2f2ee09
tags: ["macOS extended attributes", "xattr", "com.apple.provenance", "Python virtual environment (.venv)", "commandrun"]
timestamp: 2026-11-27T17:41:59.483849+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

Executed a terminal command to inspect macOS extended attributes on virtual environment files. All three checked files (.gitignore, pyvenv.cfg, bin/python) carry the com.apple.provenance attribute. This was a routine diagnostic with exit code 0.

## Facts
- Command: xattr -l .venv/.gitignore; echo === pyvenv.cfg ===; xattr -l .venv/pyvenv.cfg; echo === bin/python ===; xattr -l .venv/bin/python | head -5
- Workdir: /Users/davec/Desktop/DXF/imgtagplus
- Exit code: 0, no error
- Output shows com.apple.provenance attributes present on .venv/.gitignore, .venv/pyvenv.cfg, and .venv/bin/python

## Concepts
- macOS extended attributes
- xattr
- com.apple.provenance
- Python virtual environment (.venv)

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/.gitignore`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/pyvenv.cfg`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python`

_Importance: 2 · Confidence: 1_
