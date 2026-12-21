---
type: CommandRun
title: Tesseract OCR batch TSV extraction cancelled
description: Shell command via hermes_tools terminal was explicitly stopped before completion
resource: agentmemory://observation/obs_mtkeqrb9_54c0c6f727d9
tags: ["Tesseract OCR", "TSV output", "fas زبان فارسی", "ara العربية", "command execution cancelled", "commandrun"]
timestamp: 2026-09-02T18:06:24.450445+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A shell command was launched to run Tesseract OCR in TSV mode on multiple PNG image crops, generating separate fas and ara language outputs into /tmp/tt/tsvout. The execute_code tool was abandoned by an explicit stop request before any output could be captured, so it is unknown whether the OCR succeeded or what files were produced.

## Facts
- Tool: execute_code via hermes_tools terminal
- Command: batch tesseract OCR on crops2/*.png and zoom2/crop_*.png in /tmp/tt
- Output format: TSV using config file /tmp/tt/configs/tsv
- Languages: fas (Persian/Farsi) and ara (Arabic)
- PSM mode: 6 (single uniform block of text)
- Environment: TESSDATA_PREFIX=/tmp/tt, TESSDATA_CONFIGS=/tmp/tt/configs
- Output directory: /tmp/tt/tsvout
- Status: execution cancelled — explicit stop requested, output not produced

## Concepts
- Tesseract OCR
- TSV output
- fas زبان فارسی
- ara العربية
- command execution cancelled

## Files
- `/tmp/tt`
- `/tmp/tt/configs/tsv`
- `/tmp/tt/tsvout`

_Importance: 5 · Confidence: 1_
