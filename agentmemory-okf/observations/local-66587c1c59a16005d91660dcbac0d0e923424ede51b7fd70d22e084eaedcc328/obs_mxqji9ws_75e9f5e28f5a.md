---
type: CommandRun
title: Run Reveal Helper Tests
description: Executing python3 reveal-helper.test.py to verify resolution logic
resource: agentmemory://observation/obs_mxqji9ws_75e9f5e28f5a
tags: ["Unicode normalization", "NFC (Normalization Form Canonical Composition)", "NFD (Normalization Form Canonical Decomposition)", "filesystem character encoding", "commandrun"]
timestamp: 2026-12-16T19:45:13.132688+00:00
source: agentmemory
session_id: local-66587c1c59a16005d91660dcbac0d0e923424ede51b7fd70d22e084eaedcc328
importance: 7
confidence: 1
---
# Summary

The test suite for reveal-helper failed on two tests related to Unicode normalization (NFC/NFD). The failures suggest a mismatch between disk representation and recorded names for accented characters, leading to 'unknown category' errors during resolution.

## Facts
- Ran 26 tests in 0.967s
- Test failure: test_nfc_on_disk_matches_nfd_record (AssertionError: 'invalid' != 'ok')
- Test failure: test_unicode_nfd_on_disk_matches_nfc_record (AssertionError: 'invalid' != 'ok')
- Failure cause: directory/folder not found under temporary root due to Unicode normalization issues (e.g., 'naïve.dxf', 'café.dxf')

## Concepts
- Unicode normalization
- NFC (Normalization Form Canonical Composition)
- NFD (Normalization Form Canonical Decomposition)
- filesystem character encoding

## Files
- `/tmp/hermes-verify-reveal/reveal-helper.test.py`

_Importance: 7 · Confidence: 1_
