---
type: file_write
title: Wrote per-interpreter stdlib + transitive local-helper audit script
description: /private/tmp/qc-seven3.py
resource: agentmemory://observation/obs_muuqby9o_c1eb4af4e451
tags: ["Python stdlib audit", "transitive import resolution", "ast.parse static analysis", "find_spec importability check", "file_write"]
timestamp: 2026-10-05T04:08:13.113542+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A Python audit script was written to /private/tmp/qc-seven3.py that performs per-interpreter stdlib and transitive local-helper dependency analysis. It fixes two defects from a prior audit: applying one interpreter's stdlib to all candidates, and only analyzing entry scripts instead of resolving helper imports transitively. The script reads helpers as text, parses with ast, and uses find_spec to check importability without executing any module code.

## Facts
- Tool: write_file; bytes_written: 9301; dirs_created: true; verified: true; lint status: ok
- Resolved path: /private/tmp/qc-seven3.py
- Script audits per-interpreter stdlib modules using each interpreter's own sys.stdlib_module_names (fixes misclassification across versions like tomllib)
- Resolves local helper module imports transitively (depth <= 6) via ast.parse and find_spec without executing module bodies
- Supports interpreters: SYSPY (/usr/bin/python3), TOOLS (~/.hermes/tools/python-3*/bin/python3), VENV (~/.hermes/hermes-agent/.venv/bin/python3)
- Falls back to deriving stdlib names from disk for Python 3.9 which lacks sys.stdlib_module_names

## Concepts
- Python stdlib audit
- transitive import resolution
- ast.parse static analysis
- find_spec importability check

## Files
- `/private/tmp/qc-seven3.py`

_Importance: 5 · Confidence: 1_
