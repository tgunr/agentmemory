---
type: FileRead
title: Read PopoverView.swift lines 276-379 (Now view and stepRow)
description: freefall macOS app, SwiftUI popover interface
resource: agentmemory://observation/obs_mxw5o8ov_b8560a21fbc2
tags: ["SwiftUI TimelineView", "Task progress UI", "accessibilityValue", "fileread"]
timestamp: 2026-12-20T18:04:33.919396+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Read a slice of PopoverView.swift covering the "Now" task view and step row rendering. The Now view uses a periodic TimelineView to display live elapsed time and step progress, with a Stop button. Step rows show status-dependent text and timing. The recent view starts at the end of the slice.

## Facts
- File: app/Sources/FreefallApp/PopoverView.swift, lines 276-379
- Contains `now(_ t: TaskRecord)` view with TimelineView periodic 0.25s refresh, showing task title, elapsed duration, Stop button, and step list with vertical timeline
- Contains `stepRow(_ s: Step, time: Double)` rendering step glyph, text, and either countdown ("in X s") for waiting status or elapsed seconds for completed steps
- Step rows use accessibilityValue combining status rawValue and totalMs seconds
- Beginning of `recent` view with "See all" button calling openHistory
- Animation: Theme.Motion.soft applied to t.steps changes

## Concepts
- SwiftUI TimelineView
- Task progress UI
- accessibilityValue

## Files
- `app/Sources/FreefallApp/PopoverView.swift`

_Importance: 3 · Confidence: 1_
