---
type: file_write
title: Write model_edit.py script for Hermes config YAML editing
description: Post-tool call observation for write_file
resource: agentmemory://observation/obs_mta79kjk_1f567aeb6477
tags: ["YAML config editing", "regex-based file modification", "Hermes config.yaml", "file_write"]
timestamp: 2026-08-26T14:39:23.454474+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

A Python utility script was written to /tmp/model_edit.py that edits Hermes config.yaml files by surgically replacing the top-level `model:` block using regex, avoiding full YAML re-parse/re-dump that could re-flow existing multi-line scalars. The script replaces an existing model block in place or appends it at EOF if none exists. The write operation completed successfully with verification and lint passing.

## Facts
- Wrote 1224 bytes to /tmp/model_edit.py (resolved to /private/tmp/model_edit.py)
- Script surgically replaces top-level `model:` block in Hermes config.yaml without full YAML re-parse
- Usage: model_edit.py <config_path> <default> <provider> <base_url> <context_length>
- Replaces existing `model:` block in place via regex; appends at EOF if absent
- Write verified, lint status ok, dirs created

## Concepts
- YAML config editing
- regex-based file modification
- Hermes config.yaml

## Files
- `/tmp/model_edit.py`

_Importance: 5 · Confidence: 1_
