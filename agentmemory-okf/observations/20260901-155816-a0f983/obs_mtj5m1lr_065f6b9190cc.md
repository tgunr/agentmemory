---
type: file_edit
title: Fix None-safe DALL-E prompt extraction in chatgpt_to_okf.py
description: Patched asset metadata handling in /Users/davec/.hermes/scripts/chatgpt_to_okf.py
resource: agentmemory://observation/obs_mtj5m1lr_065f6b9190cc
tags: ["Python dict .get chaining", "None-safe nested access", "ChatGPT export parsing", "file_edit"]
timestamp: 2026-09-01T21:03:01.786856+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

A patch was applied to the chatgpt_to_okf.py script to safely extract a DALL-E prompt from nested asset metadata. The refactor guards against None values in intermediate dict levels, improving robustness when parsing ChatGPT conversation exports.

## Facts
- Edited file: /Users/davec/.hermes/scripts/chatgpt_to_okf.py
- Replaced `name = p.get("metadata", {}).get("dalle", {}).get("prompt") or ""` with `md = p.get("metadata") or {}` then `name = (md.get("dalle") or {}).get("prompt") or ""`
- Change makes nested .get chain robust when metadata or dalle key is None instead of a dict, preventing AttributeError
- Patch reported success with lint status ok and empty output

## Concepts
- Python dict .get chaining
- None-safe nested access
- ChatGPT export parsing

## Files
- `/Users/davec/.hermes/scripts/chatgpt_to_okf.py`

_Importance: 3 · Confidence: 1_
