---
type: file_edit
title: Patched synthetic test to use rectangles with single-pixel break
description: Inlay investigation scratchpad test case 'one_broken_inlay'
resource: agentmemory://observation/obs_mx9aoz0o_245c45cb8f52
tags: ["synthetic test", "inlay detection", "false confidence", "OpenCV", "file_edit"]
timestamp: 2026-12-04T18:06:24.072835+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

Modified a synthetic test case in the inlay investigation to use two rectangles with a precisely controlled single-pixel gap instead of circles with a broken line. The test documents a known false-confidence bug where the second shape leaks into the background while still reporting success.

## Facts
- File: /Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py
- Replaced two circles with a broken line between them with two rectangles (25,90)-(85,150) and (115,90)-(175,150)
- Introduced a single-pixel break: closed copy then set a[90,145]=(255,255,255)
- Added assertion that exactly one pixel differs from the closed version
- Test expects status 'ok' and regions==1 for 'one_broken_inlay'
- Comment notes known false confidence: second shape leaked to background
- Asserts out[120,145] is black (0,0,0)

## Concepts
- synthetic test
- inlay detection
- false confidence
- OpenCV

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py`

_Importance: 5 · Confidence: 1_
