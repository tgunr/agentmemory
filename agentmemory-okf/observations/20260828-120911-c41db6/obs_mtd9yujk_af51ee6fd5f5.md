---
type: Error
title: Failed to read PNG image via read_file
description: Attempted to read a binary .png file with read_file, which rejected it as binary
resource: agentmemory://observation/obs_mtd9yujk_af51ee6fd5f5
tags: ["binary file handling", "image inspection / vision_analyze", "computer-use screenshot cache", "error"]
timestamp: 2026-08-28T18:18:20.573236+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

An attempt to read a cached PNG screenshot failed because the read_file tool only handles text files. The error suggests using the vision_analyze tool or terminal for binary inspection, so the image content could not be retrieved through that path.

## Facts
- Tool used: read_file with path /Users/davec/.hermes/cache/images/computer_use_e91f705046324630ae913ff6cc8160ec.png
- Error: "Cannot read binary file ... (.png). Use vision_analyze for images, or terminal to inspect binary files."
- The file is a cached computer-use screenshot/image in .hermes/cache/images/

## Concepts
- binary file handling
- image inspection / vision_analyze
- computer-use screenshot cache

## Files
- `/Users/davec/.hermes/cache/images/computer_use_e91f705046324630ae913ff6cc8160ec.png`

_Importance: 2 · Confidence: 1_
