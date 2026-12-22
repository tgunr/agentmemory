---
type: file_edit
title: Added Farsi vs Arabic OCR discrimination guide to image-analysis reference
description: Patch applied to image-analysis-and-ocr.md
resource: agentmemory://observation/obs_mtkhkwl3_649516d504eb
tags: ["OCR script discrimination Farsi Arabic", "Tesseract fas ara language models", "hard-signal character detection", "ffmpeg scdet scene detection", "yt-dlp high-bitrate download", "file_edit"]
timestamp: 2026-09-02T19:25:50.194021+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A patch tool inserted a comprehensive new section into the image-analysis-and-ocr.md reference file. The section provides hard-signal character discrimination (Persian-only letters and digits absent from Arabic) and a recommended pipeline for OCR on video/social-media footage, including tooling (yt-dlp, ffmpeg, Tesseract fas/ara models) and pitfalls to avoid.

## Facts
- New section "Distinguishing Farsi vs Arabic (or Other Arabic-Script Variants)" added to /Users/davec/.hermes/skills/productivity/productivity-tools/references/image-analysis-and-ocr.md
- Hard-signal Persian-only letters identified: پ چ ژ گ
- Hard-signal Persian-Indic digits identified: ۰ ۱ ۲ ۳ ۴ ۵ ۶ ۷ ۸ ۹
- Recommended 5-step pipeline for video/social-media footage including yt-dlp, ffmpeg scdet, Lanczos upscaling, dual-model Tesseract (fas and ara), and audio transcription corroboration
- Pitfalls documented: Vision defaults to ar-SA, Tesseract confidence 10-70% under blur, web_extract empty for short-form video URLs
- Patch operation succeeded; lint skipped for .md files

## Concepts
- OCR script discrimination Farsi Arabic
- Tesseract fas ara language models
- hard-signal character detection
- ffmpeg scdet scene detection
- yt-dlp high-bitrate download

## Files
- `/Users/davec/.hermes/skills/productivity/productivity-tools/references/image-analysis-and-ocr.md`

_Importance: 5 · Confidence: 1_
