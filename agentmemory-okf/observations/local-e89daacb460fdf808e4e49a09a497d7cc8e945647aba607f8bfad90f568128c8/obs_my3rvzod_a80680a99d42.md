---
type: FileRead
title: Read classify_items.py urgency classifier script
description: cron script for LLM-based item classification
resource: agentmemory://observation/obs_my3rvzod_a80680a99d42
tags: ["Python script", "LLM-based classification", "proactive-monitor pattern", "threshold filtering", "item deduplication", "fileread"]
timestamp: 2026-12-26T02:00:50.269769+00:00
source: agentmemory
session_id: local-e89daacb460fdf808e4e49a09a497d7cc8e945647aba607f8bfad90f568128c8
importance: 5
confidence: 1
---
# Summary

A read_file tool call successfully retrieved classify_items.py, a Python script that classifies candidate items by urgency using an LLM monitor model. The script implements a proactive-monitor pattern where only items meeting a threshold are emitted, with silent suppression for empty results and non-zero exit on failure, enabling quiet cron intervals without spam.

## Facts
- File path: /Users/davec/.hermes/installs/adec73681f2cc6e4/environments/7d7cf4daa8e04bbeab6c65a37a3d7208/workspace/cron/scripts/classify_items.py
- Script classifies candidate items by urgency/importance and emits only urgent ones via stdout
- Uses proactive-monitor pattern: JSON list input (stdin or --input-file), auxiliary monitor model scores batch, items at/above --threshold are printed
- Empty stdout triggers [SILENT]/empty-stdout path to suppress delivery; classifier failure exits non-zero
- ID keys: id, guid, message_id, url, link; view keys: title, subject, summary, text, body, from, sender, url
- Usage: cat items.json | python classify_items.py --threshold 7 --criteria "Urgent if ..."
- Input supports JSON list or {"items": [...]} wrapper; tolerates markdown fences in model output

## Concepts
- Python script
- LLM-based classification
- proactive-monitor pattern
- threshold filtering
- item deduplication

## Files
- `/Users/davec/.hermes/installs/adec73681f2cc6e4/environments/7d7cf4daa8e04bbeab6c65a37a3d7208/workspace/cron/scripts/classify_items.py`

_Importance: 5 · Confidence: 1_
