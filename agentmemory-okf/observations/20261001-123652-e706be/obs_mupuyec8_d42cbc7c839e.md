---
type: file_edit
title: Refactor tagging_client fixture from sandbox_root to work_dir
description: tests/test_server_tagging.py
resource: agentmemory://observation/obs_mupuyec8_d42cbc7c839e
tags: ["pytest fixture", "monkeypatch", "undefined variable", "file_edit"]
timestamp: 2026-10-01T18:18:47.957551+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The fixture was changed to create a work directory and stop patching FFSA_ENABLED and SANDBOX_ROOT. This edit introduced an undefined sandbox_root reference elsewhere in the test, so the test file needs follow-up cleanup before it can run.

## Facts
- Modified the tagging_client fixture in /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py.
- Replaced sandbox_root setup with work_dir = tmp_path / "work" and removed FFSA_ENABLED and SANDBOX_ROOT monkeypatch overrides.
- Lint passed, but LSP reports "sandbox_root" is not defined at line 43:36.

## Concepts
- pytest fixture
- monkeypatch
- undefined variable

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 5 · Confidence: 1_
