---
type: CommandRun
title: Timed single OCR frame processing
description: Single OCR call took about 32 seconds wall-clock time
resource: agentmemory://observation/obs_mtkdvsrd_b5e1b854ccee
tags: ["OCR performance", "timing benchmark", "commandrun"]
timestamp: 2026-09-02T17:42:19.988690+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A single OCR invocation on frame `f_0100.png` completed successfully but took approximately 32.4 seconds of wall-clock time. This indicates OCR processing is the dominant bottleneck and should guide parallelization or batching decisions for processing all frames.

## Facts
- Command ran in /tmp/tt as `time ./ocr frames/f_0100.png > /dev/null`
- Real elapsed time was 32.431 seconds
- User CPU time was 3.604 seconds and system CPU time was 0.151 seconds
- Command exited successfully with status 0
- Terminal tool call duration was 56.98 seconds

## Concepts
- OCR performance
- timing benchmark

## Files
- `/tmp/tt/ocr`
- `/tmp/tt/frames/f_0100.png`

_Importance: 5 · Confidence: 1_
