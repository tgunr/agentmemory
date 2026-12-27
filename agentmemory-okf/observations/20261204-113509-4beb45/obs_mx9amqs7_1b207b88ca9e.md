---
type: CommandRun
title: Ran inlay investigation mask tests
description: Python expected masks and Node browser tests completed successfully
resource: agentmemory://observation/obs_mx9amqs7_1b207b88ca9e
tags: ["CV region mask", "adaptive threshold", "pixel-identical test", "inlay investigation", "commandrun"]
timestamp: 2026-12-04T18:04:40.087257+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

The inlay investigation test suite completed successfully, confirming the generated CV region masks match expected pixel masks and that adaptive thresholding and fallback behavior work as intended. A remaining limitation is that a one-pixel gap can silently suppress a second shape while still reporting an ok status.

## Facts
- Command ran expected_masks.py then browser_tests.cjs from /Users/davec/.hermes/cache/scratch/inlay_investigation
- Exit code was 0 with no error
- Output reported pixel-identical CV region masks 1 120, 12 72, and 13 218
- Tests passed for actual pixel masks, nested black island, adaptive threshold, and ambiguous/blank fallback
- Limitation noted: a one-pixel gap silently suppresses the second shape despite status ok

## Concepts
- CV region mask
- adaptive threshold
- pixel-identical test
- inlay investigation

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/expected_masks.py`
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/browser_tests.cjs`

_Importance: 5 · Confidence: 1_
