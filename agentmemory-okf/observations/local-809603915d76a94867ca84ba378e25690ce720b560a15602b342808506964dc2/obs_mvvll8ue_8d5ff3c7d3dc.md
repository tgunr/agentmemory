---
type: file_edit
title: Refactor printLabel success message logic
description: Updating ItemCodePrintView.swift to use dynamic descriptors
resource: agentmemory://observation/obs_mvvll8ue_8d5ff3c7d3dc
tags: ["Swift string interpolation", "Conditional logic", "User feedback UI", "file_edit"]
timestamp: 2026-10-30T23:22:57.152156+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 4
confidence: 1
---
# Summary

The `printLabel` function was modified to improve the user feedback message. Instead of always printing the item code, it now dynamically selects between the code and the display name based on the availability of a code.

## Facts
- Replaced static code-based print message with a dynamic descriptor
- Added a `descriptor` constant that uses `hasCode` boolean to toggle between code and display name
- The message now uses format: “[code]” or “[name]”

## Concepts
- Swift string interpolation
- Conditional logic
- User feedback UI

## Files
- `/Users/davec/Desktop/BoxLocator/BoxLocator/ItemCodePrintView.swift`

_Importance: 4 · Confidence: 1_
