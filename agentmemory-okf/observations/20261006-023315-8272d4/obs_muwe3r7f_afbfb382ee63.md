---
type: file_edit
title: Refactor test spy to call ensure_sibling_png directly
description: tests/test_app_runtime.py
resource: agentmemory://observation/obs_muwe3r7f_afbfb382ee63
tags: ["test mocking", "spy pattern", "sibling PNG generation", "file_edit"]
timestamp: 2026-10-06T08:01:27.672245+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A test spy was refactored to emulate the real Tagger by calling ensure_sibling_png directly instead of delegating to real_tag_image. The surrounding patch context manager and assertions were removed, likely because they moved to a different test or fixture. The change keeps the captured_use_png tracking and limits returned results by max_tags.

## Facts
- Modified /Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py via patch tool
- Replaced real_tag_image delegation with direct ensure_sibling_png call in spy_tag_image
- Removed inline patch("imgtagplus.tagger.Tagger", ...) block and its assertions
- Removed fetch_xmp_tags helper function
- Lint status: ok, no output

## Concepts
- test mocking
- spy pattern
- sibling PNG generation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py`

_Importance: 5 · Confidence: 1_
