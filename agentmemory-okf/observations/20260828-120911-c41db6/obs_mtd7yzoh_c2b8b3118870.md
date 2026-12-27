---
type: CommandRun
title: Inspect Hermes UI element cache JSON
description: Loaded and filtered accessibility elements from Hermes cache file
resource: agentmemory://observation/obs_mtd7yzoh_c2b8b3118870
tags: ["accessibility tree", "UI element cache", "computer_use", "commandrun"]
timestamp: 2026-08-28T17:22:27.993737+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Executed Python to load a JSON cache of UI/accessibility elements for the Hermes window and filtered elements in the left 520px region sorted by y. The cache contained 237 elements; the left region showed the main window and three small buttons along the top edge. This is exploratory inspection of the computer_use element cache.

## Facts
- File: /Users/davec/.hermes/cache/computer_use/elements_0607b378f10d423fb7dac22e085c24df.json
- Data is a dict with 237 total elements under key "elements"
- Window AXWindow "Hermes" bounds: [1877, 31, 2126, 1409]
- Left region x in [1877, 2397] contains 4 elements: window plus 3 AXButtons at x=1900, 1923, 1946 (y=40, 16x16)

## Concepts
- accessibility tree
- UI element cache
- computer_use

## Files
- `/Users/davec/.hermes/cache/computer_use/elements_0607b378f10d423fb7dac22e085c24df.json`

_Importance: 4 · Confidence: 1_
