---
type: CommandRun
title: BTT data store key search returns no matches
description: Searched BetterTouchTool WAL file for kilo_/sk_/ak_ prefixed strings
resource: agentmemory://observation/obs_mwclzfyh_2c3212e74fa8
tags: ["BetterTouchTool", "WAL file", "zcat", "grep pattern matching", "macOS Application Support", "commandrun"]
timestamp: 2026-11-11T21:06:04.534879+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

A terminal command searched the BetterTouchTool data store WAL file for strings matching API-key-like prefixes (kilo_, sk_, ak_). The search returned no matches, printing only the "== done" sentinel, which suggests the target keys are either stored elsewhere, not yet flushed to this WAL file, or use different naming conventions.

## Facts
- Command searched btt_data_store.version_6_954_build_2026101902-wal using zcat -f and grep for strings matching ^(kilo|sk|ak)_
- Only output was "== done" — no matching keys were found in the WAL segment
- Exit code 0; command completed successfully but produced no results
- Working directory: /Users/davec/Library/Application Support/BetterTouchTool

## Concepts
- BetterTouchTool
- WAL file
- zcat
- grep pattern matching
- macOS Application Support

## Files
- `~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902-wal`

_Importance: 3 · Confidence: 1_
