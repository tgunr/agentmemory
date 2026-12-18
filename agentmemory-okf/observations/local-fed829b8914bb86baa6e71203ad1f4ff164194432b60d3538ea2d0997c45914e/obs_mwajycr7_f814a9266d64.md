---
type: CommandRun
title: Git diff for extensions.factor
description: Reviewing commit 968a08f in FactorWork repository
resource: agentmemory://observation/obs_mwajycr7_f814a9266d64
tags: ["Factor programming", "UI gadgets", "pack pattern", "ui.gadgets", "commandrun"]
timestamp: 2026-11-10T10:33:42.157320+00:00
source: agentmemory
session_id: local-fed829b8914bb86baa6e71203ad1f4ff164194432b60d3538ea2d0997c45914e
importance: 4
confidence: 1
---
# Summary

The user inspected a specific git commit to understand how the color-picker pack example was implemented. This reveals the pattern for creating new UI gadgets and packs within the Factor environment.

## Facts
- Commit 968a08f added a color-picker pack example.
- Modified USING clause in extensions/extensions.factor to include ui.gadgets and ui.gadgets.packs.
- Introduced new words: <pack-color-picker> and pack-color-picker-window.
- The color-picker utilizes vertical <pack> with color-sliders, color-preview, and color-status gadgets.

## Concepts
- Factor programming
- UI gadgets
- pack pattern
- ui.gadgets

## Files
- `extensions/extensions.factor`

_Importance: 4 · Confidence: 1_
