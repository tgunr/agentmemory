---
type: CommandRun
title: OCR comparison of image crops in Persian vs Arabic
description: Ran tesseract OCR on cropped images comparing fas and ara languages, checking for Persian-specific characters
resource: agentmemory://observation/obs_mtkh1ow9_aa85796939c3
tags: ["OCR", "Tesseract", "پنقره detect فارسی (Persian character detection)", "language model comparison", "commandrun"]
timestamp: 2026-09-02T19:10:53.764410+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

Ran a Python script using tesseract OCR to compare Farsi (fas) and Arabic (ara) recognition on cropped image files, specifically looking for Persian-specific characters like پگچژ and the Persian yeh. Two crops (c00_f100.png and c07_f160.png) were confirmed to contain Persian text under the Farsi language model, while all other crops showed no Persian-specific characters in either language.

## Facts
- Command executed via hermes_tools terminal with TESSDATA_PREFIX=/tmp/tt
- OCR ran on crops2/*.png and zoom2/crop_*.png using tesseract with --psm 6 and TSV output
- Persian-specific characters checked: پگچژ and Persian yeh (ی, U+06CC) vs Arabic yeh (ي)
- Only two crops showed Persian-specific characters in Farsi OCR: c00_f100.png (words: ی ۷ ۰ ۵8:۱۱ ۵۱۱۱۵۲۱) and c07_f160.png (words: ور :۵ اه ۱ ۹)
- All other crops returned no Persian characters in either language
- Arabic language OCR did not detect Persian-specific characters in any crop
- Command completed successfully in 29.31 seconds, exit code 0

## Concepts
- OCR
- Tesseract
- پنقره detect فارسی (Persian character detection)
- language model comparison

## Files
- `/tmp/tt/crops2/*.png`
- `/tmp/tt/zoom2/crop_*.png`

_Importance: 5 · Confidence: 1_
