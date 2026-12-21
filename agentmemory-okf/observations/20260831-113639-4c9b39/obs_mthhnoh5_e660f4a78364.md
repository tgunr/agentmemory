---
type: file_edit
title: Expanded detect_source to support six known sources
description: Patch applied to okf_to_agentmemory.py
resource: agentmemory://observation/obs_mthhnoh5_e660f4a78364
tags: ["source detection", "filename prefix parsing", "import adapters", "KNOWN_SOURCES", "file_edit"]
timestamp: 2026-08-31T17:04:41.124172+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 5
confidence: 1
---
# Summary

A patch generalized the detect_source function in okf_to_agentmemory.py to recognize abacus, grok, chatgpt, and claude in addition to hermes and kilo. It introduced a shared KNOWN_SOURCES tuple used for filename prefix, frontmatter source, and tags fallback, making source detection scalable to new import adapters.

## Facts
- Added KNOWN_SOURCES = ("hermes", "kilo", "abacus", "grok", "chatgpt", "claude") tuple
- Replaced hardcoded fname.startswith("hermes__")/kilo__ checks with prefix = fname.split("__", 1)[0] and membership test against KNOWN_SOURCES
- Updated source fallback to check meta.get("source") against KNOWN_SOURCES instead of just ("hermes", "kilo")
- Changed tags handling from direct membership to str(meta.get("tags", "")) with iteration over KNOWN_SOURCES
- Docstring updated to reference import adapters instead of consolidate_conversations.py
- Lint status: ok; warning about partial file view from prior read

## Concepts
- source detection
- filename prefix parsing
- import adapters
- KNOWN_SOURCES

## Files
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
