---
type: CommandRun
title: Recompiled Categorize Panel Voice macOS app
description: swiftc build of CategorizePanel.swift into .app bundle, killed old instances
resource: agentmemory://observation/obs_mwzf73h7_1389b526afd5
tags: ["Swift compilation", "macOS app bundle", "Speech framework AVAudioNode installTap deprecation", "killall process management", "commandrun"]
timestamp: 2026-11-27T20:14:46.363367+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A terminal command recompiled the Categorize Panel Voice macOS application from a single Swift source file, linking Speech, AppKit, and AVFoundation frameworks. The build succeeded with a deprecation warning about installTap being deprecated in macOS 27.0, then terminated any existing instances of the app before reporting readiness.

## Facts
- Compiled /tmp/categorize-panel/CategorizePanel.swift with swiftc into $HOME/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel
- Linked frameworks: Speech, AppKit, AVFoundation
- Warning: installTap(onBus:bufferSize:format:block:) deprecated in macOS 27.0 at line 138
- Killed lingering processes: CategorizePanel and categorize-panel-voice via killall
- Exit code 0, build succeeded ("Rebuilt and ready")

## Concepts
- Swift compilation
- macOS app bundle
- Speech framework AVAudioNode installTap deprecation
- killall process management

## Files
- `/tmp/categorize-panel/CategorizePanel.swift`
- `$HOME/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel`

_Importance: 5 · Confidence: 1_
