---
type: Error
title: Swift Vision OCR compile error: supportedRecognitionLanguages is instance method
description: Extracted 252 frames from /tmp/tt/video.mp4 at 1 fps; OCR binary failed to build
resource: agentmemory://observation/obs_mtkds3g3_6d3ce5caae13
tags: ["Vision framework OCR", "Swift compile error", "Arabic/Persian text recognition", "error"]
timestamp: 2026-09-02T17:39:27.212954+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

The frame extraction succeeded (252 frames), but the Swift OCR helper failed to compile because supportedRecognitionLanguages() was called as a static method instead of on a VNRecognizeTextRequest instance. The binary was never built, so no OCR ran. Need to instantiate a request first (or drop the --langs probe) before proceeding.

## Facts
- 252 frames extracted to /tmp/tt/frames/f_%04d.png at 1 fps
- Swift compile error: instance member 'supportedRecognitionLanguages' cannot be used on type 'VNRecognizeTextRequest'
- OCR binary /tmp/tt/ocr was not produced, so --langs query failed
- Recognition languages requested: ar-SA and fa-IR; accurate level; language correction disabled

## Concepts
- Vision framework OCR
- Swift compile error
- Arabic/Persian text recognition

## Files
- `/tmp/tt/ocr.swift`
- `/tmp/tt/video.mp4`

_Importance: 5 · Confidence: 1_
