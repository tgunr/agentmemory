---
type: CommandRun
title: OCR sweep of 12 video frames using Vision and Tesseract
description: Attempted Arabic/Farsi OCR on frames 0102, 0047, 0103, 0108, 0109, 0104, 0101, 0009, 0048, 0082, 0002, 0080 in /tmp/tt
resource: agentmemory://observation/obs_mtkefqxp_294ccdefa346
tags: ["OCR", "Tesseract OCR", "Arabic (ara)", "Farsi (fas)", "PSM 11 sparse text", "Vision(ar-SA)", "shell loop", "frame extraction", "commandrun"]
timestamp: 2026-09-02T17:57:50.743397+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

An OCR verification sweep was executed across 12 selected frames, combining a Vision(ar-SA) helper with Tesseract for Farsi and Arabic. The command reported success but returned no output text at all, suggesting the OCR helper, frame files, or tesseract invocation did not produce readable results and needs diagnosis.

## Facts
- Ran via execute_code using hermes_tools.terminal with a 590-second timeout; the command completed with exit_code 0 in 20.26 seconds.
- Loop iterated over 12 frame numbers: 0102, 0047, 0103, 0108, 0109, 0104, 0101, 0009, 0048, 0082, 0002, 0080, reading files at /tmp/tt/frames/f_${n}.png.
- For each frame it ran ./ocr $f and piped output through awk -F'\t' '$6+0>0.3 {printf "%s | ", $7}' to print only fields whose numeric score in column 6 exceeds 0.3.
- It also ran tesseract twice per frame with TESSDATA_PREFIX=/tmp/tt, using -l fas and -l ara with --psm 11, stripped blank lines, and truncated each result to 250 characters.
- Despite the success status, stdout contained only a single newline (1 byte); no per-frame echo lines or OCR text were captured, so the sweep produced no usable text.

## Concepts
- OCR
- Tesseract OCR
- Arabic (ara)
- Farsi (fas)
- PSM 11 sparse text
- Vision(ar-SA)
- shell loop
- frame extraction

## Files
- `/tmp/tt`
- `/tmp/tt/frames/f_0102.png`
- `/tmp/tt/frames/f_0047.png`
- `/tmp/tt/frames/f_0103.png`
- `/tmp/tt/frames/f_0108.png`
- `/tmp/tt/frames/f_0109.png`
- `/tmp/tt/frames/f_0104.png`
- `/tmp/tt/frames/f_0101.png`
- `/tmp/tt/frames/f_0009.png`
- `/tmp/tt/frames/f_0048.png`
- `/tmp/tt/frames/f_0082.png`
- `/tmp/tt/frames/f_0002.png`
- `/tmp/tt/frames/f_0080.png`

_Importance: 4 · Confidence: 1_
