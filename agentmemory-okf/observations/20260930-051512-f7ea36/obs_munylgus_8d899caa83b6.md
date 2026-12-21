---
type: file_edit
title: Document provider_usage in status bar config comment
description: Comment-only update in hermes_cli config defaults
resource: agentmemory://observation/obs_munylgus_8d899caa83b6
tags: ["status_bar config", "CLI status bar", "provider_usage", "Kilo meter", "file_edit"]
timestamp: 2026-09-30T10:25:10.801954+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 2
confidence: 1
---
# Summary

A comment-only edit was made in the Hermes CLI config defaults to document the provider_usage status bar item. This improves discoverability of available status bar fields without changing runtime behavior.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py.
- Added provider_usage (Kilo meter, TUI only) to the comment listing status bar status items after yolo.
- The comment also states narrow terminals still drop context_detail, prompt_elapsed, and idle_since.
- Patch returned success with lint status ok and no lint output.

## Concepts
- status_bar config
- CLI status bar
- provider_usage
- Kilo meter

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 2 · Confidence: 1_
