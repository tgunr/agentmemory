---
type: file_edit
title: Update no_vector test to use MagicMock tagger
description: Patch in tests/test_app_runtime.py
resource: agentmemory://observation/obs_mupxgpur_03a44fb94402
tags: ["unittest.mock.patch", "MagicMock", "tag_image mock assertion", "no_vector behavior", "XMP sidecar output", "file_edit"]
timestamp: 2026-10-01T19:29:01.916502+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

Updated a runtime test so the mocked Tagger is a MagicMock instead of FakeTagger, then asserted tag_image was not called. This verifies that vector-disabled execution exits successfully and does not create skipped.xmp.

## Facts
- Edited /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py
- Replaced FakeTagger with MagicMock tagger when patching imgtagplus.tagger.Tagger in a test using no_vector=True
- Changed the assertion from tagger_cls.return_value.tag_image.assert_not_called() to tagger.tag_image.assert_not_called()
- Test still asserts exit_code == 0 and that skipped.xmp does not exist
- Patch succeeded with lint status ok

## Concepts
- unittest.mock.patch
- MagicMock
- tag_image mock assertion
- no_vector behavior
- XMP sidecar output

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py`

_Importance: 4 · Confidence: 1_
