---
type: discovery
title: PopClip extension debug output discovered in docs
description: Terminal command inspected PopClip dev docs and found how to enable Console.app debug logging
resource: agentmemory://observation/obs_mxuefv5s_3ed3ecbc79c9
tags: ["PopClip extension debugging", "Console.app", "JavaScriptCore", "print() function", "macOS defaults write", "discovery"]
timestamp: 2026-12-19T12:34:27.328300+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

A terminal command inspected local and remote PopClip developer documentation, discovering how extension debug output works. The docs reveal that PopClip's print() function sends debug info to Console.app, but only after enabling it via a defaults write com.pilotmoon.popclip EnableExtensionDebug -bool YES command and restarting PopClip. This is relevant for debugging PopClip JavaScript extensions running on JavaScriptCore.

## Facts
- Command read /tmp/pc-js.md lines 90-130, then downloaded https://www.popclip.app/dev/index.md to /tmp/pc-index.md
- Grep located "Debug output" section at lines 115-130+ of /tmp/pc-index.md
- Debug output is enabled with: defaults write com.pilotmoon.popclip EnableExtensionDebug -bool YES, then Quit and restart PopClip
- Debug output is viewed in Console.app filtering by Process "PopClip" and Category "Extension"
- PopClip scripts use the global print() function for debug output
- PopClip runs on Apple's JavaScriptCore engine with ES2023+ features on macOS 13 and later
- Task ID: 95b237b5-d313-4eeb-abc6-383bc93ac0d7; exit code 0; no error

## Concepts
- PopClip extension debugging
- Console.app
- JavaScriptCore
- print() function
- macOS defaults write

## Files
- `/tmp/pc-js.md`
- `/tmp/pc-index.md`

_Importance: 5 · Confidence: 1_
