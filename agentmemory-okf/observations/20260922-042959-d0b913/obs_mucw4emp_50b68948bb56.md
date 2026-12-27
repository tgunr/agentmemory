---
type: CommandRun
title: Investigated _leftMouseDownStartedInNativeWindowChrome in window.m sendEvent
description: grep and sed inspection of crates/warpui/src/platform/mac/objc/window.m
resource: agentmemory://observation/obs_mucw4emp_50b68948bb56
tags: ["Objective-C sendEvent event handling", "macOS NSEvent mouse event dispatching", "native window chrome vs content view", "drag and drop workaround CLD-2581", "@available(macOS 27, *) version check", "commandrun"]
timestamp: 2026-09-22T16:30:27.595145+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A terminal command searched for all usages of _leftMouseDownStartedInNativeWindowChrome and printed the sendEvent: implementation in window.m. The output reveals a macOS-specific event-handling workaround where mouse-down events originating in native window chrome are tracked via a BOOL flag, and subsequent mouse-up/dragged events are conditionally forwarded either to super or to the content view depending on that flag, gated behind @available(macOS 27, *). This matters because it explains how Warp handles window dragging and resize interactions while working around a Cocoa event dispatch bug.

## Facts
- _leftMouseDownStartedInNativeWindowChrome is a BOOL ivar declared at line 370 of crates/warpui/src/platform/mac/objc/window.m
- It is set to YES at line 475 when NSEventTypeLeftMouseDown targets a native window button (chrome)
- It is set to [self eventIsOverResizeEdge:event] at line 479 for non-button mouse downs
- In NSEventTypeLeftMouseUp and NSEventTypeLeftMouseDragged cases, @available(macOS 27, *) guards dispatching to [super sendEvent:event] vs [self.contentView mouseUp:event] based on this flag
- The flag is reset to NO at line 502 after LeftMouseUp handling
- The custom dispatching works around inconsistent Cocoa event redirection that breaks drag-and-drop for panes and tabs (CLD-2581)

## Concepts
- Objective-C sendEvent event handling
- macOS NSEvent mouse event dispatching
- native window chrome vs content view
- drag and drop workaround CLD-2581
- @available(macOS 27, *) version check

## Files
- `crates/warpui/src/platform/mac/objc/window.m`

_Importance: 5 · Confidence: 1_
