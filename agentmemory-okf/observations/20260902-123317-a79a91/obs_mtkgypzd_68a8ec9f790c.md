---
type: CommandRun
title: Tesseract TSV output failed due to missing output directory
description: OCR command run via execute_code with Persian language and TSV config
resource: agentmemory://observation/obs_mtkgypzd_68a8ec9f790c
tags: ["Tesseract OCR", "TSV output directory creation", "فارسی OCR / Persian OCR", "commandrun"]
timestamp: 2026-09-02T19:08:35.204553+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

A tesseract OCR command was executed to produce TSV output from a PNG image using the Farsi language model. The command failed because the output directory /tmp/tt/tsvout/ did not exist, so neither the TSV file nor its contents could be created. The output directory must be created before running tesseract with TSV output.

## Facts
- Command copied crops2/c03_f109.png to /tmp/tt/tmp_img.png and ran tesseract with -l fas --psm 6 and tsv config
- TESSDATA_PREFIX was set to /tmp/tt
- Tesseract error: "could not create TSV output file: No such file or directory" because /tmp/tt/tsvout/ did not exist
- head command also failed: /tmp/tt/tsvout/test.tsv not found
- Exit code was 0 despite the error; duration 21.85 seconds, 128 bytes output

## Concepts
- Tesseract OCR
- TSV output directory creation
- فارسی OCR / Persian OCR

## Files
- `/tmp/tt/tmp_img.png`
- `/tmp/tt/tsvout/test.tsv`
- `/opt/homebrew/share/tessdata/configs/tsv`

_Importance: 4 · Confidence: 1_
