---
type: CommandRun
title: Investigate printing and label sizing logic
description: Searching git history and settings diff for print-related implementation
resource: agentmemory://observation/obs_mvvljarq_a720656f0b5f
tags: ["iOS printing", "Label printer backend", "SwiftUI @StateObject", "commandrun"]
timestamp: 2026-10-30T23:21:26.339005+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 4
confidence: 1
---
# Summary

The user attempted to locate the implementation of 'ItemCodePrintView' and 'showingCodePrint' through git history but found no immediate results. However, the diff in SettingsView.swift reveals the existence of 'LabelPrinterManager' and 'LabelPrinterBackend', providing a lead for label printing logic.

## Facts
- Git history search for 'ItemCodePrintView' and 'showingCodePrint' returned no recent matches in the head of the log.
- SettingsView.swift uses LabelPrinterManager.shared via @StateObject.
- LabelPrinterBackend.allCases is used in a Picker for backend selection.
- Recent changes updated UI text to clarify label dimensions (width across tape vs length along print) using millimetres.

## Concepts
- iOS printing
- Label printer backend
- SwiftUI @StateObject

## Files
- `BoxLocator/SettingsView.swift`

_Importance: 4 · Confidence: 1_
