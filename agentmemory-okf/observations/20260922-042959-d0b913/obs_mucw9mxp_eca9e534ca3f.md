---
type: FileRead
title: Read window.m panel creation and resize edge logic
description: crates/warpui/src/platform/mac/objc/window.m lines 740-800 and 455-470
resource: agentmemory://observation/obs_mucw9mxp_eca9e534ca3f
tags: ["Objective-C NSWindow", "WarpPanel", "macOS window style masks", "NSFloatingWindowLevel", "fileread"]
timestamp: 2026-09-22T16:34:31.642700+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Developer inspected two sections of window.m to understand how pinned floating panels are created and how resize-edge hit-testing works on macOS. The output confirms NSFloatingWindowLevel usage, test mode window ordering overrides, and the resizable guard in eventIsOverResizeEdge.

## Facts
- makeKeyAndOrderFront: and orderOut: have testMode branches that track z-positioning via windowOrderForTests instead of modifying the global window stack
- positionPinnedPanel sets self.level = NSFloatingWindowLevel, collectionBehavior includes CanJoinAllSpaces and FullScreenAuxiliary, sets movable to NO, then calls makeKeyAndOrderFront:nil
- createWithContentRect:metalDevice:hidingTitleBar:backgroundBlurRadiusPixels:withTestMode: builds WarpPanel with styleMask warpWindowMask | NSWindowStyleMaskNonactivatingPanel, optionally adding NSWindowStyleMaskFullSizeContentView
- eventIsOverResizeEdge: returns NO if NSWindowStyleMaskResizable is not set, otherwise queries _resizeDirectionForMouseLocation: and checks it is not -1

## Concepts
- Objective-C NSWindow
- WarpPanel
- macOS window style masks
- NSFloatingWindowLevel

## Files
- `crates/warpui/src/platform/mac/objc/window.m`

_Importance: 3 · Confidence: 1_
