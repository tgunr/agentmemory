---
type: file_edit
title: Add Arabic-script OCR section to productivity skill doc
description: Patch to SKILL.md for image-analysis-and-ocr
resource: agentmemory://observation/obs_mtkhkfvl_ed1d852fb55a
tags: ["OCR", "Arabic script", "Farsi vs Arabic language identification", "Tesseract fas ara", "multilingual OCR", "file_edit"]
timestamp: 2026-09-02T19:25:28.541315+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

A documentation patch added a new Arabic-script OCR section to the productivity skill file. It explains how to distinguish Farsi from Arabic signage in photos/video by detecting hard-signal characters and language-specific Tesseract models rather than relying on confidence scores alone.

## Facts
- Modified /Users/davec/.hermes/skills/productivity/productivity-tools/SKILL.md via patch
- Added section "Multilingual Arabic-script OCR (`image-analysis-and-ocr`)"
- Guidance covers distinguishing Farsi vs Arabic using script-specific letters rather than confidence alone
- References references/image-analysis-and-ocr.md for full workflow: scene-cut stabilization, high-bitrate rescoring, Tesseract fas vs ara confidence duel
- Lists hard-signal characters (پ چ ژ گ) and Persian-Indic digits

## Concepts
- OCR
- Arabic script
- Farsi vs Arabic language identification
- Tesseract fas ara
- multilingual OCR

## Files
- `/Users/davec/.hermes/skills/productivity/productivity-tools/SKILL.md`

_Importance: 4 · Confidence: 1_
