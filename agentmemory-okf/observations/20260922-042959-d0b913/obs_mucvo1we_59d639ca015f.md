---
type: CommandRun
title: Investigation of minimum window size handling in OpenWarp
description: Terminal command run in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mucvo1we_59d639ca015f
tags: ["minimum window size", "macOS AppKit window constraints", "MIN_WINDOW_SIZE", "commandrun"]
timestamp: 2026-09-22T16:17:44.602406+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect git commit 1679cf4d0 and grep for minimum window size references across the OpenWarp codebase. Found that macOS AppKit sets min window size (480x192 normal, 124x34 test) in Objective-C window.m and host_view.m, while Rust-side winit code and persistence layer also define and enforce MIN_WINDOW_WIDTH/MIN_WINDOW_HEIGHT constants. The commit notes the minimum size is set but not actually enforced.

## Facts
- Commit 1679cf4d0 (May 14, 2026, Andy) sets minimum window size in AppKit via PR #10965 but does not enforce it, permitting absurd sizes
- Motivation for the commit was fixing a macOS tiling menu bug triggered by hovering the maximize button
- Objective-C constants: MIN_WINDOW_SIZE = {480.0, 192.0}, TEST_MIN_WINDOW_SIZE = {124.0, 34.0} in crates/warpui/src/platform/mac/objc/window.m lines 24-25
- window.m lines 324-339 assign minWindowSize to window.minSize and window.contentMinSize
- host_view.m line 138 checks size against window.minSize.height/width
- Rust constants MIN_WINDOW_WIDTH/MIN_WINDOW_HEIGHT defined in crates/warpui/src/windowing/mod.rs lines 12,14,18,20 with values 480/192 and 34/192
- winit window.rs lines 61-63 and 1319 use MIN_WINDOW_SIZE with .with_min_inner_size; event_loop/mod.rs lines 43, 912-917 enforce minimum size on resize
- app/src/persistence/sqlite.rs imports and uses MIN_WINDOW_HEIGHT/MIN_WINDOW_WIDTH at lines 47, 956-957, 2634 for window rect validation

## Concepts
- minimum window size
- macOS AppKit window constraints
- MIN_WINDOW_SIZE

## Files
- `crates/warpui/src/platform/mac/objc/window.m`
- `crates/warpui/src/platform/mac/objc/host_view.m`
- `crates/warpui/src/windowing/winit/window.rs`
- `crates/warpui/src/windowing/winit/event_loop/mod.rs`
- `crates/warpui/src/windowing/mod.rs`
- `app/src/persistence/sqlite.rs`

_Importance: 5 · Confidence: 1_
