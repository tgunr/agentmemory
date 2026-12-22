---
type: CommandRun
title: Tesseract FAS vs ARA confidence duel on Arabic-script crops
description: Ran OCR on 17 image crops comparing Persian (fas) and Arabic (ara) language model confidence
resource: agentmemory://observation/obs_mtkh0sf0_9666c54ddcc9
tags: ["Tesseract OCR", "Arabic script OCR confidence comparison", "FAS vs ARA language models", "PSM 6 TSV output parsing", "commandrun"]
timestamp: 2026-09-02T19:10:11.669989+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A Python subprocess loop ran Tesseract OCR on each crop twice (fas and ara), extracted Arabic-script words with confidence > 0, and compared mean confidence per crop. FAS consistently outperformed ARA on most crops, while ARA won only on c05_f115, crop_h_t158, and crop_h_t160. This informs which OCR language model to prefer for Arabic-script document processing in this pipeline.

## Facts
- Command executed in /tmp/tt with TESSDATA_PREFIX=/tmp/tt, using tesseract --psm 6 and TSV config
- 17 crops processed from crops2/*.png and zoom2/crop_*.png
- FAS won 9 crops, ARA won 3 crops, 4 crops were ties (zero detections or equal means)
- Highest ARA mean confidence: c05_f115.png at 68.6 (1 word); highest FAS mean: crop_h_t157.png at 50.2 (1 word)
- Four crops (c01_f104, c06_f152, c08_f174, c09_f226) had zero words detected by both languages
- Script exited with code 0 after 29.25 seconds, capturing 1125 bytes of output

## Concepts
- Tesseract OCR
- Arabic script OCR confidence comparison
- FAS vs ARA language models
- PSM 6 TSV output parsing

## Files
- `/tmp/tt/crops2/*.png`
- `/tmp/tt/zoom2/crop_*.png`
- `/opt/homebrew/share/tessdata/configs/tsv`

_Importance: 5 · Confidence: 1_
