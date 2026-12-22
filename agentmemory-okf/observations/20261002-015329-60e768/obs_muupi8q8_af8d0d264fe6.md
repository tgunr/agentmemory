---
type: file_write
title: Wrote multi-interpreter validation script qc-seven.py
description: Tool: write_file — resolved to /private/tmp/qc-seven.py
resource: agentmemory://observation/obs_muupi8q8_af8d0d264fe6
tags: ["multi-interpreter compatibility testing", "Python AST static analysis", "version pinning downgrade risk (3.14 to 3.11)", "argparse --help safety", "file_write"]
timestamp: 2026-10-05T03:45:06.986853+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A Python validation script was written to /private/tmp/qc-seven.py (8417 bytes) to re-measure seven repo commands against every interpreter bare python3 can resolve to, plus the repo venv. The re-run addresses PATH-dependent interpreter resolution (3.9.6, pyenv 3.13.2, hermes tools 3.14.7, venv 3.11) so the previous verdict is not measured against an interpreter the commands never actually run under. Checks include py_compile compilation, guarded PyYAML imports, --help only for argparse scripts, and static scanning for Python 3.12+ syntax/APIs that would break under a 3.14 to 3.11 pin.

## Facts
- Script written to /private/tmp/qc-seven.py, 8417 bytes, dirs created, verified, lint status ok
- Targets seven commands: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Interpreters checked: /usr/bin/python3 (3.9.6), ~/.hermes/tools/python-*/bin/python3, ~/.pyenv/shims/python3, ~/.hermes/hermes-agent/.venv/bin/python3 (3.11)
- Checks per script: py_compile compilation, guarded PyYAML import, --help only for argparse scripts, static scan for Python 3.12+ APIs that break under a 3.14 to 3.11 pin
- Reason for re-run: bare python3 is PATH-dependent (3.9.6, pyenv 3.13.2, hermes tools 3.14.7), so the prior works-today verdict may have been measured against an interpreter the commands never actually run under

## Concepts
- multi-interpreter compatibility testing
- Python AST static analysis
- version pinning downgrade risk (3.14 to 3.11)
- argparse --help safety

## Files
- `/private/tmp/qc-seven.py`

_Importance: 5 · Confidence: 1_
