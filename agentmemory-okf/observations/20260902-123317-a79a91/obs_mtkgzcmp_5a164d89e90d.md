---
type: CommandRun
title: Tesseract OCR tsv output test on tiny image
description: Ran tesseract on /tmp/tt/tmp_img.png with TSV config after ensuring /tmp/tt/tsvout exists
resource: agentmemory://observation/obs_mtkgzcmp_5a164d89e90d
tags: ["Tesseract OCR", "TSV output", "image preprocessing", "commandrun"]
timestamp: 2026-09-02T19:09:04.558938+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

Checked for /tmp/tt/tsvout, recreated it when missing, then ran tesseract OCR on a 2x48 pixel image with Persian language and TSV output config. The image was below Tesseract's minimum width threshold so recognition failed, but the process exited 0 and produced test.tsv in the output directory.

## Facts
- /tmp/tt/tsvout directory was missing and recreated via mkdir -p
- tesseract invoked with TESSDATA_PREFIX=/tmp/tt, language fas, psm 6, config /opt/homebrew/share/tessdata/configs/tsv
- OCR failed: Image too small to scale (2x48 vs min width of 3), Line cannot be recognized
- Process exit code was 0 despite OCR errors
- Output file test.tsv was created in /tmp/tt/tsvout/
- Command duration was 22.01 seconds, captured 162 bytes of stdout

## Concepts
- Tesseract OCR
- TSV output
- image preprocessing

## Files
- `/tmp/tt/tsvout/test.tsv`
- `/tmp/tt/tmp_img.png`
- `/opt/homebrew/share/tessdata/configs/tsv`

_Importance: 5 · Confidence: 1_
