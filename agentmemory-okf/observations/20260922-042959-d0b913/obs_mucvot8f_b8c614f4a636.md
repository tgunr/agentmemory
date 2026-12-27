---
type: CommandRun
title: Read winit drag-resize and macOS NSWindow init code
description: Inspected crates/warpui windowing code around lines 975-1005 and 321-345
resource: agentmemory://observation/obs_mucvot8f_b8c614f4a636
tags: ["drag-resize state management", "macOS NSWindow configuration", "window transparency background workaround", "commandrun"]
timestamp: 2026-09-22T16:18:20.027589+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Read two snippets of warpui windowing code to understand how drag-resize state is gated on maximized state in winit, and how the macOS NSWindow is initialized including a background alpha workaround for a Cocoa shadow gap issue.

## Facts
- Command ran in /Users/davec/Work/openwarp with exit code 0
- winit window.rs lines 975-1005 show update_drag_resize_state which disables drag-resizing when inner.window.is_maximized() is true
- window.m init_warp_nswindow sets backgroundColor to NSColor.clearColor with alpha 0.01 as a workaround for a macOS Cocoa shadow/outline gap bug
- init_warp_nswindow applies minSize/contentMinSize based on testMode vs normal mode, and configures titlebar transparency/visibility per hideTitleBar

## Concepts
- drag-resize state management
- macOS NSWindow configuration
- window transparency background workaround

## Files
- `crates/warpui/src/windowing/winit/window.rs`
- `crates/warpui/src/platform/mac/objc/window.m`

_Importance: 5 · Confidence: 1_
