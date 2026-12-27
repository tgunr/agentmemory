---
type: file_edit
title: Update image_client fixture to use work_dir and drop sandbox overrides
description: Patch in /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py
resource: agentmemory://observation/obs_mupv26yi_2caa38f0abde
tags: ["pytest fixture", "monkeypatch", "FastAPI TestClient", "sandbox root configuration", "rate limit stub", "file_edit"]
timestamp: 2026-10-01T18:21:45.014177+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

The patch updates the image_server test fixture to use a work directory and stops overriding FFSA and sandbox root settings. This may change test isolation and behavior if the server relies on SANDBOX_ROOT or FFSA_ENABLED defaults.

## Facts
- Changed the image_client pytest fixture to create tmp_path / "work" instead of tmp_path / "sandbox".
- Removed monkeypatch.setattr(server, "FFSA_ENABLED", False) and monkeypatch.setattr(server, "SANDBOX_ROOT", sandbox_root).
- Kept monkeypatch.setattr(server, "_check_rate_limit", lambda *a: True).
- Changed the fixture return value from TestClient(server.app), sandbox_root to TestClient(server.app), work_dir.
- Lint status is ok with no output.

## Concepts
- pytest fixture
- monkeypatch
- FastAPI TestClient
- sandbox root configuration
- rate limit stub

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py`

_Importance: 4 · Confidence: 1_
