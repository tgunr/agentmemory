---
type: FileRead
title: Read OpenWarp launch modal view source
description: Rust UI component for the OpenWarp onboarding modal at openwarp_launch_modal/view.rs
resource: agentmemory://observation/obs_mucj4u9d_535ae58e6e4d
tags: ["Rust UI component", "modal view", "warpui elements framework", "key binding registration", "feature list with hyperlinks", "fileread"]
timestamp: 2026-09-22T10:26:52.843219+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Read the Rust source file implementing the OpenWarp launch modal UI component. The file defines the modal's actions, events, feature items with inline links, key bindings, and close button theme, forming part of the onboarding experience in the OpenWarp application.

## Facts
- File path: /Users/davec/Work/openwarp/app/src/workspace/view/openwarp_launch_modal/view.rs
- Defines OpenWarpLaunchModalAction enum with Close and VisitRepo variants
- Defines OpenWarpLaunchModalEvent enum with Close variant
- Registers a fixed key binding for the escape key to trigger Close action
- Contains FEATURE_ITEMS constant with three feature entries: Contribute, Open Automated Development, and Introducing 'auto (open-weights)'
- Defines InlineLink and FeatureItem structs for rendering feature list with optional hyperlinks
- Defines CloseButtonTheme implementing ActionButtonTheme for modal close button styling
- Uses warpui elements framework with constants MODAL_WIDTH=420.0, HERO_HEIGHT=92.0, and asset/image URLs

## Concepts
- Rust UI component
- modal view
- warpui elements framework
- key binding registration
- feature list with hyperlinks

## Files
- `/Users/davec/Work/openwarp/app/src/workspace/view/openwarp_launch_modal/view.rs`

_Importance: 4 · Confidence: 1_
