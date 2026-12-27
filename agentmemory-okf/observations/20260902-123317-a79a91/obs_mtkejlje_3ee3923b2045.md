---
type: CommandRun
title: OCR text extracted and grouped from scene frames
description: Python script parsed /tmp/tt/scenes_ocr.txt, splitting Arabic and Latin detections per frame
resource: agentmemory://observation/obs_mtkejlje_3ee3923b2045
tags: ["OCR text extraction", "Arabic/Latin script detection", "frame-by-frame text grouping", "commandrun"]
timestamp: 2026-09-02T18:00:50.373249+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A Python script processed OCR output from scene-settle video frames, grouping text detections by frame and separating Arabic-script text from Latin ASCII text. The output shows consistent overlay text across frames about Iranian realities and government-paid visibility, with occasional Arabic detections. The result was truncated, so not all frames are visible.

## Facts
- Command ran in /tmp/tt using python3 reading scenes_ocr.txt
- OCR lines are tab-separated; fields p[0]=frame, p[5]=confidence, p[6]=text
- Detections grouped by frame file: s_t100.png through s_t158.png (output truncated)
- Per-frame detection counts range from 12 to 17
- Arabic script detected (Unicode 0x0600-0x06FF) in s_t100.png ('٥'), s_t110.png ('SO ٰBEFORE I'), s_t158.png ('انحر')
- Repeating Latin text across frames includes comments about Iran, government payments, video visibility, and realities
- Tool output truncated after s_t162.png partial entry

## Concepts
- OCR text extraction
- Arabic/Latin script detection
- frame-by-frame text grouping

## Files
- `/tmp/tt/scenes_ocr.txt`

_Importance: 5 · Confidence: 1_
