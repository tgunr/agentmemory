---
type: file_edit
title: Update source path logic in chatgpt_to_okf.py
description: Refactoring single SRC string to a list of SRC_CANDIDATES
resource: agentmemory://observation/obs_mtj5uq5c_e7d66e756c87
tags: ["path expansion", "data ingestion", "source path candidates", "file_edit"]
timestamp: 2026-09-01T21:09:46.844984+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The script was modified to support multiple potential source directories for ChatGPT data. Instead of a single hardcoded path, it now uses a list of candidates, allowing for more flexible data ingestion from different locations.

## Facts
- Replaced single string SRC with SRC_CANDIDATES list
- Added "~/data/consolidated-okf/raw/chatgpt" as a fallback candidate
- Retained existing INCOMING and BUNDLE directory paths

## Concepts
- path expansion
- data ingestion
- source path candidates

## Files
- `/Users/davec/.hermes/scripts/chatgpt_to_okf.py`

_Importance: 5 · Confidence: 1_
