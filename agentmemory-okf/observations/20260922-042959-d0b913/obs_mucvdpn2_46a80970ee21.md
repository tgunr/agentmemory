---
type: CommandRun
title: Searched codebase for resizeable/resizable and NSWindowStyleMask usages
description: OpenWarp project at /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mucvdpn2_46a80970ee21
tags: ["ResizableStateHandle", "ResizableData", "NSWindowStyleMask", "commandrun"]
timestamp: 2026-09-22T16:09:42.154008+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal command searched the OpenWarp Rust codebase for resizable-related identifiers and NSWindowStyleMask usages. The first grep returned numerous hits across warpui, warpui_core, and app crates, showing ResizableStateHandle and ResizableData are used for panel and modal resizing. The output was truncated before the StyleMask results appeared.

## Facts
- grep searched *.rs in crates/warpui, crates/warpui_core, app for set_resizeable|resizeable|with_resizable|resizable
- Found resizable references in: root_view.rs, window.rs (crates/warpui), mod.rs and resizable.rs (crates/warpui_core), lib.rs, vertical_tabs.rs, left_panel.rs, right_panel.rs, view.rs (app)
- ResizableStateHandle is used for panel resize state; ResizableData persists resizable modal sizes through restarts
- Second grep for NSWindowStyleMask|StyleMask|setStyleMask output was truncated before results shown

## Concepts
- ResizableStateHandle
- ResizableData
- NSWindowStyleMask

## Files
- `crates/warpui/examples/resizable/root_view.rs`
- `crates/warpui/src/windowing/winit/window.rs`
- `crates/warpui_core/src/elements/gui/mod.rs`
- `crates/warpui_core/src/elements/gui/resizable.rs`
- `app/src/lib.rs`
- `app/src/workspace/view/vertical_tabs.rs`
- `app/src/workspace/view/left_panel.rs`
- `app/src/workspace/view/right_panel.rs`
- `app/src/workspace/view.rs`

_Importance: 4 · Confidence: 1_
