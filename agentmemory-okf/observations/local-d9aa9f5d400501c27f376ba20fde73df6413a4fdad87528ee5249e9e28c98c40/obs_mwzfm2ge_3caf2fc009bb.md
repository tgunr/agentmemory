---
type: CommandRun
title: Rebuild and codesign Categorize Panel Voice app
description: Successful rebuild of Swift voice app with ad-hoc signing
resource: agentmemory://observation/obs_mwzfm2ge_3caf2fc009bb
tags: ["Swift macOS app", "codesigning", "AVFoundation audio capture", "commandrun"]
timestamp: 2026-11-27T20:26:24.878060+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

Rebuilt and re-signed the Categorize Panel Voice macOS app from its Swift source. The build succeeded after filtering deprecation warnings, and the app was re-signed with its entitlements so it can be launched fresh for testing via F1.

## Facts
- Compiled /tmp/categorize-panel/CategorizePanel.swift into ~/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel
- Frameworks linked: Speech, AppKit, AVFoundation
- Ad-hoc codesigned with entitlements from /tmp/categorize-panel/entitlements.plist
- Cleared log at ~/.hermes/cache/scratch/categorize-voice.log
- Exit code 0; deprecation warnings filtered from output
- Killed existing CategorizePanel process before rebuild

## Concepts
- Swift macOS app
- codesigning
- AVFoundation audio capture

## Files
- `/tmp/categorize-panel/CategorizePanel.swift`
- `/tmp/categorize-panel/entitlements.plist`
- `~/Applications/Categorize Panel Voice.app`

_Importance: 5 · Confidence: 1_
