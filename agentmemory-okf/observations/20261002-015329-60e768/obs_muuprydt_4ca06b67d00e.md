---
type: file_write
title: Write non-executing compatibility matrix audit script
description: Created /private/tmp/qc-seven2.py for static analysis of 7 unpinned commands
resource: agentmemory://observation/obs_muuprydt_4ca06b67d00e
tags: ["static analysis", "Python compatibility audit", "in-memory compile()", "importlib.util.find_spec", "file_write"]
timestamp: 2026-10-05T03:52:40.143335+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A static analysis Python script was written to /private/tmp/qc-seven2.py to generate a compatibility matrix for seven unpinned commands without executing them. It intentionally avoids side effects by never running command bodies, using in-memory compilation and module spec resolution instead of py_compile or live imports. The script replaces an earlier flawed audit and includes advisory Python version feature detection for 3.11–3.13.

## Facts
- Wrote 10949 bytes to /private/tmp/qc-seven2.py; lint status ok, dirs created, verified
- Script audits SEVEN commands: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Designed to never execute command bodies; uses in-memory compile() and importlib.util.find_spec instead of py_compile or live imports
- Corrects 3 prior audit defects: --help side effects, __pycache__ pollution, false missing-package positives from cwd=/tmp import checks
- Includes advisory regex scans for Python 3.11, 3.12, 3.13 features; authoritative syntax test is compile() under candidate interpreters

## Concepts
- static analysis
- Python compatibility audit
- in-memory compile()
- importlib.util.find_spec

## Files
- `/private/tmp/qc-seven2.py`

_Importance: 5 · Confidence: 1_
