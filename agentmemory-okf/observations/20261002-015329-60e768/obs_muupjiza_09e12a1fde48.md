---
type: file_write
title: Wrote qc-seven.py interpreter pinning analysis script
description: /private/tmp/qc-seven.py created with 9516 bytes
resource: agentmemory://observation/obs_muupjiza_09e12a1fde48
tags: ["Python interpreter pinning", "AST static analysis", "Python version compatibility", "py_compile", "バージョンピンニング", "file_write"]
timestamp: 2026-10-05T03:46:06.930441+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Created a Python analysis script to decide how to pin 7 previously unpinned commands. The script measures which interpreters resolve to bare python3 across environments, checks each script under each interpreter via py_compile, probes third-party imports in isolation, checks for PyYAML and import guards, and statically scans for Python 3.12+ syntax/APIs that a 3.11 venv pin would break. It deliberately avoids executing scripts that could do work, especially session-transfer.

## Facts
- Wrote /private/tmp/qc-seven.py (9516 bytes), verified, lint ok
- Script analyzes 7 commands: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Found bare python3 resolves to 3 different interpreters (login zsh 3.9.6, login bash pyenv 3.13.2, desktop/gateway hermes tools 3.14.7)
- Repo venv is 3.11.11; pinning to it is a downgrade from 3.14.7
- Script performs compile checks, import probes, yaml checks, argparse help checks, and static scan for 3.12+ syntax/APIs
- session-transfer must not be run with --help as it could move a session

## Concepts
- Python interpreter pinning
- AST static analysis
- Python version compatibility
- py_compile
- バージョンピンニング

## Files
- `/private/tmp/qc-seven.py`

_Importance: 5 · Confidence: 1_
