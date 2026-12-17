---
type: CommandRun
title: Run reveal-helper test suite
description: Executing Python tests for path resolution and Unicode handling
resource: agentmemory://observation/obs_mxqjgn3b_67a44840a5aa
tags: ["path traversal", "Unicode normalization (NFC/NFD)", "path normalization", "Python unittest", "commandrun"]
timestamp: 2026-12-16T19:43:56.903952+00:00
source: agentmemory
session_id: local-66587c1c59a16005d91660dcbac0d0e923424ede51b7fd70d22e084eaedcc328
importance: 6
confidence: 1
---
# Summary

The test suite for reveal-helper identified two regressions or failures related to path normalization and Unicode NFC/NFD matching. One failure involves path traversal detection blocking valid relative segments, and the other involves path resolution for specific items.

## Facts
- Two tests failed: test_dot_and_dotdot_segments_are_normalised and test_unicode_nfd_on_disk_matches_nfc_record
- AssertionError in test_dot_and_dotdot_segments_are_normalised: 'invalid' != 'ok' due to path traversal ('..') detection in "Sub Dir/./nested/../naïve 'quote' \\ back.dxf"
- AssertionError in test_unicode_nfd_on_disk_matches_nfc_record: 'no_path' != 'ok' because item has no resolvable path
- Total tests run: 24

## Concepts
- path traversal
- Unicode normalization (NFC/NFD)
- path normalization
- Python unittest

## Files
- `/tmp/hermes-verify-reveal/reveal-helper.test.py`

_Importance: 6 · Confidence: 1_
