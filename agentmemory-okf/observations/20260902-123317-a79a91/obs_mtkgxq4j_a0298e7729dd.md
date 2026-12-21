---
type: CommandRun
title: Tesseract TSV output failed due to missing output directory
description: Post-tool call verification of Tesseract TSV config and output generation
resource: agentmemory://observation/obs_mtkgxq4j_a0298e7729dd
tags: ["Tesseract OCR", "TSV output", "directory creation prerequisite", "commandrun"]
timestamp: 2026-09-02T19:07:48.735315+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A verification script ran tesseract to produce TSV output for a cropped image. The TSV config file is present, but output generation failed because the target directory /tmp/tt/tsvout/ was not created beforehand, so no TSV file was produced.

## Facts
- Tesseract command attempted to write TSV output to /tmp/tt/tsvout/test.tsv using language fas and PSM 6
- Error returned: "could not create TSV output file: No such file or directory" because /tmp/tt/tsvout/ directory does not exist
- TSV config file exists at /opt/homebrew/share/tessdata/configs/tsv
- Command exit code was 0 despite the tesseract error being captured in stdout

## Concepts
- Tesseract OCR
- TSV output
- directory creation prerequisite

## Files
- `/tmp/tt/tsvout/test.tsv`
- `/opt/homebrew/share/tessdata/configs/tsv`

_Importance: 5 · Confidence: 1_
