---
type: CommandRun
title: Searched macOS NSWindow style mask and init_warp_nswindow usage
description: openwarp mac/objc layer style mask mutation discovery
resource: agentmemory://observation/obs_mucvfswb_15ff93cab4e2
tags: ["NSWindow style mask mutation", "init_warp_nswindow", "Objective-C macOS window configuration", "commandrun"]
timestamp: 2026-09-22T16:11:19.685534+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the OpenWarp macOS Objective-C sources for style mask mutations and the init_warp_nswindow initializer. It found style mask reads in host_view.m, style mask composition with NSWindowStyleMaskResizable and checks in window.m, plus two call sites of init_warp_nswindow, establishing where window resizability and title bar behavior are configured.

## Facts
- Searched for setStyleMask/styleMask mutation and init_warp_nswindow in crates/warpui/src/platform/mac/objc
- host_view.m:100 reads NSWindowStyleMask styleMask = window.styleMask
- window.m:20 sets NSWindowStyleMaskResizable | NSWindowStyleMaskTitled in style mask setup
- window.m:461 checks (self.styleMask & NSWindowStyleMaskResizable) == 0
- init_warp_nswindow defined at window.m:321, called at lines 631 and 795
- Working directory: /Users/davec/Work/openwarp

## Concepts
- NSWindow style mask mutation
- init_warp_nswindow
- Objective-C macOS window configuration

## Files
- `./crates/warpui/src/platform/mac/objc/host_view.m`
- `./crates/warpui/src/platform/mac/objc/window.m`

_Importance: 4 · Confidence: 1_
