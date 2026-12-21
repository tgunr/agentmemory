---
type: file_edit
title: Added xattr tag assertion to test_tagged.py
description: Patch applied to verify extended attributes match original tags in tagged file test
resource: agentmemory://observation/obs_mx9ixwq0_8afa2a59d38a
tags: ["unit testing", "extended attributes (xattr)", "Python plistlib", "file_edit"]
timestamp: 2026-12-04T21:57:17.928750+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 5
confidence: 1
---
# Summary

A patch inserted a new assertion before an existing plistlib xattr check in test_tagged.py, verifying that the file's extended attributes equal self.original_tags. This strengthens test coverage for tagged file handling by confirming raw xattr values are preserved alongside parsed plist content.

## Facts
- Tool used: patch, status: ok, duration: 58ms
- Added assertion: self.assertEqual(os.getxattr(self.path,TAG), self.original_tags)
- File modified: /private/tmp/hermes-verify-panel-audit/test_tagged.py
- Task ID: sa-0-b3f21736, Call ID: call_s6yruH1IeL9qVjz9xKyL7UDS
- Lint status: ok, no errors reported

## Concepts
- unit testing
- extended attributes (xattr)
- Python plistlib

## Files
- `/private/tmp/hermes-verify-panel-audit/test_tagged.py`

_Importance: 5 · Confidence: 1_
