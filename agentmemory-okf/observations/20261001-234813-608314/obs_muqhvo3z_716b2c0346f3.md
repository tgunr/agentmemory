---
type: file_edit
title: Add Any type hints to _put test helper
description: test_tag_crud.py
resource: agentmemory://observation/obs_muqhvo3z_716b2c0346f3
tags: ["Python type hints", "Pyright static type checking", "missing import Any", "file_edit"]
timestamp: 2026-10-02T05:00:31.821037+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The _put test helper in test_tag_crud.py was updated to use explicit typing: **body is now annotated as Any and the return type changed from object to Any. Lint passes, but Pyright flags two errors because Any is not imported/defined in the module, so the edit introduces undefined variable diagnostics that need to be resolved by adding the import.

## Facts
- Changed _put signature from `def _put(client: TestClient, route: str, image: Path, **body) -> object:` to `def _put(client: TestClient, route: str, image: Path, **body: Any) -> Any:`
- File modified: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
- Lint status: ok
- Pyright reports ERROR [67:63] and [67:71]: "Any" is not defined [reportUndefinedVariable]
- Edit applied via patch tool under post_tool_call hook

## Concepts
- Python type hints
- Pyright static type checking
- missing import Any

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
