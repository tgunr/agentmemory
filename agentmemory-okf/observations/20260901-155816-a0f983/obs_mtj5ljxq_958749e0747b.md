---
type: file_write
title: Created chatgpt_to_okf.py converter script
description: Python script converting ChatGPT export conversations into OKF v0.1 JSON and bundle markdown docs
resource: agentmemory://observation/obs_mtj5ljxq_958749e0747b
tags: ["OKF v0.1", "ChatGPT export parsing", "conversation tree reconstruction", "media placeholders", "idempotent file generation", "file_write"]
timestamp: 2026-09-01T21:02:38.890142+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 6
confidence: 1
---
# Summary

A new Python utility was created to convert a local ChatGPT data export into OKF v0.1 documents and human-readable bundle files. It reconstructs the visible conversation branch from the export's message tree and filters out internal reasoning and non-user/assistant content. The script passes lint and is safe to rerun because outputs are keyed by conversation id.

## Facts
- Script written to /Users/davec/.hermes/scripts/chatgpt_to_okf.py, 6441 bytes, verified, lint status ok.
- Reads /tmp/chatgpt-export/User Online Activity/conversations-*.json (new split format, list of conversation objects with tree-structured mapping of message nodes).
- Writes OKF JSON per conversation to ~/data/consolidated-okf/incoming/chatgpt/ and rendered bundle docs to ~/data/consolidated-okf/bundle/chatgpt__<id>.md.
- Reconstructs active branch by walking current_node back to root via parent pointers, then renders messages oldest-first to match the UI view.
- Extracts text parts and multimodal_text; generates image placeholders include prompts up to 200 chars; other media become placeholders with type and asset id.
- Skips thoughts, reasoning_recap, system/hidden/tool messages and visually hidden messages.
- Idempotent: output filenames keyed by conversation id, reruns overwrite existing files.

## Concepts
- OKF v0.1
- ChatGPT export parsing
- conversation tree reconstruction
- media placeholders
- idempotent file generation

## Files
- `/Users/davec/.hermes/scripts/chatgpt_to_okf.py`

_Importance: 6 · Confidence: 1_
