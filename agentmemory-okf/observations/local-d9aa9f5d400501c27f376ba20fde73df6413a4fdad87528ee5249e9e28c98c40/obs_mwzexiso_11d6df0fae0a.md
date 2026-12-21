---
type: CommandRun
title: Swift tool compiled successfully with deprecation warning
description: Compiled CategorizePanel.swift into executable using terminal
resource: agentmemory://observation/obs_mwzexiso_11d6df0fae0a
tags: ["Swift compilation", "AVFoundation installTap deprecation", "macOS framework linking", "commandrun"]
timestamp: 2026-11-27T20:07:19.656671+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A Swift source file was compiled into a macOS application executable using swiftc with Speech, AppKit, and AVFoundation frameworks. The compilation succeeded (exit code 0) but produced a deprecation warning that installTap is deprecated in macOS 27.0, indicating the code uses an older AVFoundation audio tap API that will need updating for future macOS compatibility.

## Facts
- Command: swiftc -o "$HOME/Applications/categorize-panel-voice" -framework Speech -framework AppKit -framework AVFoundation /tmp/categorize-panel/CategorizePanel.swift
- Exit code: 0, status: ok, duration: 8415ms
- Warning: installTap(onBus:bufferSize:format:block:) deprecated in macOS 27.0 at line 132 of CategorizePanel.swift
- Frameworks linked: Speech, AppKit, AVFoundation
- Output binary path: $HOME/Applications/categorize-panel-voice

## Concepts
- Swift compilation
- AVFoundation installTap deprecation
- macOS framework linking

## Files
- `/tmp/categorize-panel/CategorizePanel.swift`
- `$HOME/Applications/categorize-panel-voice`

_Importance: 5 · Confidence: 1_
