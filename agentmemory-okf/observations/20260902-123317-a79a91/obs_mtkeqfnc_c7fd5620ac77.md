---
type: CommandRun
title: Tesseract OCR on Persian image with config listing
description: Ran tesseract TSV output on crops2/c03_f109.png with fas language and --list-configs
resource: agentmemory://observation/obs_mtkeqfnc_c7fd5620ac77
tags: ["tesseract OCR", "Persian OCR (fas)", "OCR TSV output", "تسنسراکت OCR فارسی", "commandrun"]
timestamp: 2026-09-02T18:06:09.331605+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

Executed a shell command that ran tesseract OCR in TSV mode on a small Persian-language image (2x48 pixels), producing partial Persian text output plus scale warnings, then listed available tesseract config files. The image was too small for reliable OCR recognition.

## Facts
- Command ran via hermes_tools.terminal with 120s timeout, exit_code 0, duration 22.65s
- TESSDATA_PREFIX set to /tmp/tt; OCR image path: crops2/c03_f109.png
- OCR output included Persian text: "سل یماس", "۱", "۰۰۵(", "ی"
- Warnings: "read_params_file: Can't open tsv", "Image too small to scale!! (2x48 vs min width of 3)", "Line cannot be recognized!!"
- tesseract --list-configs showed usage help and config files: alto, ambigs.train, api_config, bigram, box.train
- Output captured 709 bytes total, not truncated

## Concepts
- tesseract OCR
- Persian OCR (fas)
- OCR TSV output
- تسنسراکت OCR فارسی

## Files
- `crops2/c03_f109.png`

_Importance: 4 · Confidence: 1_
