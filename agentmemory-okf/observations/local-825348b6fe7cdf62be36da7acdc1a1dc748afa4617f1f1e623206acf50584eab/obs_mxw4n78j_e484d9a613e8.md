---
type: CommandRun
title: Grepped PopoverView.swift for UI sections
description: Located Settings, model offers, shortcut, and Live mode controls in the popover
resource: agentmemory://observation/obs_mxw4n78j_e484d9a613e8
tags: ["SwiftUI", "popover UI", "Live mode", "settings navigation", "commandrun"]
timestamp: 2026-12-20T17:35:45.763347+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The grep identified where PopoverView.swift exposes Settings entry points, model offer actions, shortcut change controls, and the Live mode toggle. This helps navigate the popover UI when editing related behavior.

## Facts
- Command: grep for Settings, Models, Voice, Permissions, Live in app/Sources/FreefallApp/PopoverView.swift
- Line 8 declares openSettings closure
- Lines 122 and 124 provide model offer buttons that open Settings
- Line 155 is a Settings button with accessibility label "Settings"
- Line 207 relates to a held shortcut and line 216 provides a Change button
- Lines 233-245 implement the Live mode toggle with accessibility label "Live mode"
- Line 363 provides another Settings button

## Concepts
- SwiftUI
- popover UI
- Live mode
- settings navigation

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/PopoverView.swift`

_Importance: 2 · Confidence: 1_
