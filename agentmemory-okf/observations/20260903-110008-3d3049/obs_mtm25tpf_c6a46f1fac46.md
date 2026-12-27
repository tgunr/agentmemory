---
type: CommandRun
title: Searched BetterTouchTool prefs for specific UUID
description: queried com.hnc.Bettertouchtool defaults for UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
resource: agentmemory://observation/obs_mtm25tpf_c6a46f1fac46
tags: ["BetterTouchTool", "macOS defaults plist", "UUID configuration lookup", "BTT設定検索", "commandrun"]
timestamp: 2026-09-03T21:49:44.733879+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A terminal command searched the BetterTouchTool macOS preference domain for a specific trigger/action UUID. No matching entry was found, indicating that UUID does not exist in the current BTT configuration. This may be part of investigating or debugging BTT shortcuts or automations.

## Facts
- Command: defaults read com.hnc.Bettertouchtool 2>/dev/null | grep -A 30 "8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5" | head -60
- Output was empty (no matching configuration found)
- Exit code 0, no error

## Concepts
- BetterTouchTool
- macOS defaults plist
- UUID configuration lookup
- BTT設定検索

## Files
- `com.hnc.Bettertouchtool`

_Importance: 2 · Confidence: 1_
