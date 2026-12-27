---
type: FileRead
title: Read window.m style mask and window creation code
description: crates/warpui/src/platform/mac/objc/window.m lines 1-40 and 600-650
resource: agentmemory://observation/obs_mucvutsu_51eba07d0170
tags: ["AppKit NSWindow style mask", "Objective-C window creation", "WarpWindow / WarpPanel", "fileread"]
timestamp: 2026-09-22T16:23:00.698352+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Inspected the top of window.m to confirm the default NSWindow style mask and constants, then inspected the window creation class method around line 600-650 to understand how WarpWindow and WarpPanel are instantiated and configured from Objective-C. This establishes how macOS windows are styled and created in the Warp UI codebase.

## Facts
- warpWindowMask = NSWindowStyleMaskClosable | NSWindowStyleMaskMiniaturizable | NSWindowStyleMaskResizable | NSWindowStyleMaskTitled
- DEFAULT_TITLEBAR_HEIGHT = 28.0 points; MIN_WINDOW_SIZE = {480.0, 192.0}; TEST_MIN_WINDOW_SIZE = {124.0, 34.0}
- windowOrderForTests tracks windows by windowNumber for test mode; fullscreenManager enforces one fullscreen transition at a time
- createWithContentRect:metalDevice:hidingTitleBar:backgroundBlurRadiusPixels:withTestMode: creates WarpWindow, adds FullSizeContentView mask when hideTitleBar, then calls init_warp_nswindow
- WarpPanel subclasses NSPanel and can display above fullscreen apps; has windowState, _titleBarHeightConstraint, _configuredTitlebarHeight ivars

## Concepts
- AppKit NSWindow style mask
- Objective-C window creation
- WarpWindow / WarpPanel

## Files
- `crates/warpui/src/platform/mac/objc/window.m`

_Importance: 4 · Confidence: 1_
