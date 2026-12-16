---
type: file_edit
title: Update nightly OKF indexing script
description: Refactoring external-platform adapter execution logic
resource: agentmemory://observation/obs_mtj5uptx_a2bdc6718bc1
tags: ["idempotent scripts", "shell scripting", "data pipeline", "automation", "file_edit"]
timestamp: 2026-09-01T21:09:46.434996+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The nightly indexing script was modified to simplify the execution of external-platform adapters. Instead of checking for specific temporary directories, the script now calls the adapters directly, relying on their internal idempotent logic and archive fallback mechanisms.

## Facts
- Removed conditional directory checks for chatgpt-export and abacus-export.
- The adapters (chatgpt_to_okf.py and abacus_to_okf.py) now run unconditionally.
- Adapters are designed to be idempotent and handle auto-fallback to raw archives internally.

## Concepts
- idempotent scripts
- shell scripting
- data pipeline
- automation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
