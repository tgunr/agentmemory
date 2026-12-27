---
type: FileRead
title: Read tests/conftest.py pytest fixtures
description: Single fixture providing a fake sample image path
resource: agentmemory://observation/obs_muwddk9a_42ae0e118af1
tags: ["pytest fixtures", "tmp_path", "test image fixture", "fileread"]
timestamp: 2026-10-06T07:41:05.611594+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 2
confidence: 1
---
# Summary

Read the test conftest file. It defines a single `sample_image` fixture that writes fake image bytes to a temporary JPEG path, used by tests needing an image file without real image data.

## Facts
- File path: tests/conftest.py
- Defines pytest fixture `sample_image(tmp_path: Path) -> Path`
- Fixture creates tmp_path/sample.jpg containing b"fake image bytes" and returns the Path
- 12 lines, 247 bytes, not truncated

## Concepts
- pytest fixtures
- tmp_path
- test image fixture

## Files
- `tests/conftest.py`

_Importance: 2 · Confidence: 1_
