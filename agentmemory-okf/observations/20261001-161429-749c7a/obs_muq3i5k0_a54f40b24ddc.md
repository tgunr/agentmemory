---
type: FileRead
title: Read app.py core helpers: _tag_with, _prompt_on_error, run entry
description: Lines 35-112 of imgtagplus/app.py
resource: agentmemory://observation/obs_muq3i5k0_a54f40b24ddc
tags: ["CLIP tagging", "VLM tagging", "error handling", "threading timeout", "fileread"]
timestamp: 2026-10-01T22:18:06.621053+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read the middle section of app.py exposing the tagger dispatch helper, runtime formatter, and error-prompt logic. These helpers coordinate CLIP vs VLM tagging paths and user interaction on failures. The run() function begins at line 112.

## Facts
- _tag_with dispatches tagger.tag_image by capability: CLIP-style taggers (with precompute_tag_embeddings) receive tags=TAGS, threshold, max_tags; VLM taggers receive only max_tags
- _format_runtime converts seconds into zero-padded HH:MM:SS string
- _prompt_on_error returns True to continue; honors continue_on_error (immediate continue) and silent (immediate abort)
- In interactive mode, spawns daemon thread reading input with timeout; auto-continues on timeout; treats "n"/"no" as abort
- run function signature takes args Namespace and optional progress_callback

## Concepts
- CLIP tagging
- VLM tagging
- error handling
- threading timeout

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
