---
type: CommandRun
title: Verified xcbeautify and QuickLook Release app bundles
description: Terminal check of tool availability and built QuickLook app products
resource: agentmemory://observation/obs_mw9pru8c_4abc55282d63
tags: ["xcbeautify", "macOS app bundles", "QuickLook build products", "Xcode Release configuration", "commandrun"]
timestamp: 2026-11-09T20:28:49.736334+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 3
confidence: 1
---
# Summary

A terminal check confirmed xcbeautify is available and enumerated QuickLook Release app bundles, including CAD Quick Look and two DXF Quick Look variants. This helps determine which QuickLook extensions are built and ready for further packaging or testing.

## Facts
- xcbeautify is installed at /opt/homebrew/bin/xcbeautify.
- The command completed with exit code 0 and no error output.
- QuickLook Release build products include CAD Quick Look.app, DXF Quick Look 2.app, and DXF Quick Look.app.
- The first 10 ~/Applications/*.app entries included AI Studio.app, Amazon.app, CAD Quick Look.app, ChatLLM.app, DeepSeek.app, Gateway.app, Grok.app, Label Red.app, NC Viewer.app, and Open WebUI.app.

## Concepts
- xcbeautify
- macOS app bundles
- QuickLook build products
- Xcode Release configuration

## Files
- `/opt/homebrew/bin/xcbeautify`
- `QuickLook/build/Build/Products/Release/CAD Quick Look.app`
- `QuickLook/build/Build/Products/Release/DXF Quick Look 2.app`
- `QuickLook/build/Build/Products/Release/DXF Quick Look.app`

_Importance: 3 · Confidence: 1_
