---
type: CommandRun
title: Git show of two macOS window commits (4aeeebfc8, ec27d06d7)
description: Inspected diffs for native window chrome events and macOS version check fixes
resource: agentmemory://observation/obs_mucwau4q_808b3cb06e86
tags: ["macOS window chrome", "native window events", "WarpWindow", "macOS 27 availability", "Objective-C window subclassing", "commandrun"]
timestamp: 2026-09-22T16:35:27.624088+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 6
confidence: 1
---
# Summary

Two related commits were inspected. The first (4aeeebfc8) adds native window chrome detection helpers to WarpWindow in window.m, enabling hit-testing of standard window buttons and resize edges. The second (ec27d06d7) fixes a macOS version check by restructuring the @available(macOS 27) condition so that non-native-chrome mouse events are properly routed to contentView instead of being dropped.

## Facts
- Commit 4aeeebfc8 (by lia) modifies crates/warpui/src/platform/mac/objc/window.m, 63 insertions, 2 deletions
- Adds NSWindow PrivateAPI category declaring _resizeDirectionForMouseLocation:
- Adds WarpWindow category methods: standardWindowButtonAtEvent: and eventIsOverResizeEdge:
- standardWindowButtonAtEvent: checks close/miniaturize/zoom buttons for hit testing
- eventIsOverResizeEdge: uses _resizeDirectionForMouseLocation: to detect resize edges on resizable windows
- Commit ec27d06d7 restructures macOS 27 availability checks: splits the combined condition into nested if-else, routing mouseUp/mouseDragged to contentView when not in native chrome
- Both commits deal with preserving native window chrome event handling on macOS 27

## Concepts
- macOS window chrome
- native window events
- WarpWindow
- macOS 27 availability
- Objective-C window subclassing

## Files
- `crates/warpui/src/platform/mac/objc/window.m`

_Importance: 6 · Confidence: 1_
