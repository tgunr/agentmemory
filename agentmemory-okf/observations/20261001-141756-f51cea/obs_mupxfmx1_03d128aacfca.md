---
type: file_edit
title: Update test RecordingTagger.tag_image signature to explicit kwargs
description: Test fake tagger now matches real AI tagger API signature
resource: agentmemory://observation/obs_mupxfmx1_03d128aacfca
tags: ["test double / FakeTagger", "tag_image signature", "keyword arguments", "pytest runtime tests", "file_edit"]
timestamp: 2026-10-01T19:28:11.457635+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

The test double RecordingTagger was updated so its tag_image method uses the explicit signature (image_path, tags=None, threshold=0.25, max_tags=20) instead of **kwargs, aligning the fake with the real tagger interface used by the app runtime tests. This makes the test verify that the app passes the expected keyword arguments (tags, threshold, max_tags).

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py
- Changed `def tag_image(self, image_path, **kwargs):` to `def tag_image(self, image_path, tags=None, threshold=0.25, max_tags=20):` inside `RecordingTagger(FakeTagger)`
- Method still records `seen["path"] = image_path` and returns `[("cnc part", 0.9)]`
- Lint status: ok

## Concepts
- test double / FakeTagger
- tag_image signature
- keyword arguments
- pytest runtime tests

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py`

_Importance: 4 · Confidence: 1_
