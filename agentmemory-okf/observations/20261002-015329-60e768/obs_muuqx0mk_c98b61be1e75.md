---
type: CommandRun
title: Checked imports of two Hermes skill scripts
description: AST inspection of snapshot.py and projects.py dependency imports
resource: agentmemory://observation/obs_muuqx0mk_c98b61be1e75
tags: ["AST parsing", "Python imports", "Hermes skill scripts", "commandrun"]
timestamp: 2026-10-05T04:24:35.945283+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 2
confidence: 1
---
# Summary

An AST scan confirmed both skill scripts exist and enumerated their top-level module imports. snapshot.py has minimal standard-library dependencies, while projects.py uses several standard-library modules plus PyYAML.

## Facts
- /Users/davec/.hermes/skills/macos/python-examine/scripts/snapshot.py exists
- snapshot.py imports: re, subprocess, sys
- /Users/davec/.hermes/skills/productivity/projects/scripts/projects.py exists
- projects.py imports: __future__, argparse, datetime, json, os, pathlib, re, shutil, sqlite3, sys, typing, yaml

## Concepts
- AST parsing
- Python imports
- Hermes skill scripts

## Files
- `/Users/davec/.hermes/skills/macos/python-examine/scripts/snapshot.py`
- `/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 2 · Confidence: 1_
