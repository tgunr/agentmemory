---
type: CommandRun
title: Tesseract OCR inspection of Persian-character crops
description: Ran fas and ara OCR models on c00_f100.png and c07_f160.png to diagnose Persian digit/letter detection
resource: agentmemory://observation/obs_mtkh2eiv_669a4137623b
tags: ["Tesseract OCR", "Persian language model (fas)", "Arabic language model (ara)", "TSV OCR output format", "commandrun"]
timestamp: 2026-09-02T19:11:26.979778+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

The agent ran tesseract OCR with Persian (fas) and Arabic (ara) language models on two image crops that previously produced Persian-specific characters, to compare recognition quality and confidence scores across language models. The fas model output shows various Persian/Arabic digits and words detected with confidence values, while the ara model output was truncated. This is diagnostic work to understand OCR behavior on Persian script content.

## Facts
- Command executed via hermes_tools.terminal with 120s timeout in /tmp/tt
- Two crops inspected: crops2/c00_f100.png (Persian ۷ + ی) and crops2/c07_f160.png (Persian ۱)
- OCR run with TESSDATA_PREFIX=/tmp/tt, tesseract configs at /opt/homebrew/share/tessdata/configs/tsv, --psm 6
- TSV output filtered for word-level tokens (field 11 non-empty) with confidence > 30 (field 10)
- Persian model (fas) detected tokens including ۷, ی, ۰, ۵, کی, یه, عمط, ۱, ۳۲, etc.
- Arabic model (ara) results were partially shown before output truncation
- Output includes bounding boxes, confidence scores, and recognized text per token

## Concepts
- Tesseract OCR
- Persian language model (fas)
- Arabic language model (ara)
- TSV OCR output format

## Files
- `/tmp/tt/crops2/c00_f100.png`
- `/tmp/tt/crops2/c07_f160.png`

_Importance: 5 · Confidence: 1_
