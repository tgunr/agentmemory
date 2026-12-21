---
type: file_edit
title: Removed FFSA/sandbox definitions from server.py, breaking references
description: Deletion of FFSA_ENABLED, SANDBOX_ROOT and _assert_sandbox leaves 12 undefined-name errors
resource: agentmemory://observation/obs_muptt3cc_7e71ae8641d5
tags: ["FastAPI server", "path sandbox validation", "_assert_sandbox", "environment flag IMGTAGPLUS_FFSA", "undefined variable LSP diagnostics", "sandbox access control", "file_edit"]
timestamp: 2026-10-01T17:46:40.808736+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 7
confidence: 1
---
# Summary

The patch deleted the FastAPI sandbox/unrestricted-browsing configuration block and the _assert_sandbox guard from server.py without removing or relocating their usages. The file is now in a broken state with 12 Pyright undefined-variable errors across endpoints, suggesting the definitions were meant to be moved to another module or the deletion was unintended.

## Facts
- Edit removed from /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py: FFSA_ENABLED (os.environ IMGTAGPLUS_FFSA == "1"), SANDBOX_ROOT (IMGTAGPLUS_SANDBOX_DIR env or ./sandbox, created with mkdir(exist_ok=True)), and helper _assert_sandbox(path) which raised HTTPException 403 "Access denied: path outside sandbox" when path resolved outside SANDBOX_ROOT unless FFSA_ENABLED.
- Only context retained was _serialize_image_record(image_path: Path) -> dict[str, object].
- Patch succeeded (lint status ok) but Pyright reports 12 introduced errors: FFSA_ENABLED undefined at lines 219, 233 (x2), 247, 226, 288; SANDBOX_ROOT undefined at 219, 228; _assert_sandbox undefined at 273, 306, 378, 379.
- Warning: file was last read with offset/limit pagination (partial view), so remaining pages should be read before further overwriting.

## Concepts
- FastAPI server
- path sandbox validation
- _assert_sandbox
- environment flag IMGTAGPLUS_FFSA
- undefined variable LSP diagnostics
- sandbox access control

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 7 · Confidence: 1_
