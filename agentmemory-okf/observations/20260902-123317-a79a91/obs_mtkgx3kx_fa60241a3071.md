---
type: CommandRun
title: List /tmp/tt directory contents and count subdirectories
description: Python terminal command inspecting video/OCR processing workspace
resource: agentmemory://observation/obs_mtkgx3kx_fa60241a3071
tags: ["video OCR processing pipeline", "frame extraction", "directory listing", "commandrun"]
timestamp: 2026-09-02T19:07:19.514976+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

Executed a terminal listing via Python's hermes_tools to inspect the /tmp/tt workspace, which contains video processing artifacts including frames, OCR outputs, scene detection logs, and cropped image directories. The workspace holds 252 frames, OCR results across multiple files, and processed video/audio assets, indicating an active video OCR/analysis pipeline.

## Facts
- /tmp/tt/ contains 44 entries including frames/, frames4/, scenes/, crops/, crops2/, zoom/, zoom2/
- frames/ has 252 items, zoom/ has 18 items, zoom2/ has 12 items
- ocr_all.txt has 2035 lines; ocr_4fps.txt also present
- Video assets: video.mp4 (17.6MB), video_h264.mp4 (37.3MB), audio.wav (8MB)
- OCR traineddata models present: ara.traineddata (12.6MB), fas.traineddata (3.3MB)
- Command exited with code 0, output fully captured (2840 bytes)

## Concepts
- video OCR processing pipeline
- frame extraction
- directory listing

## Files
- `/tmp/tt/`
- `/tmp/tt/frames/`
- `/tmp/tt/frames4/`
- `/tmp/tt/zoom/`
- `/tmp/tt/zoom2/`
- `/tmp/tt/ocr_all.txt`
- `/tmp/tt/video.mp4`
- `/tmp/tt/video_h264.mp4`

_Importance: 3 · Confidence: 1_
