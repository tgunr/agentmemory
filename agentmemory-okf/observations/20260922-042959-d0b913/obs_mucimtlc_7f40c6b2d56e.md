---
type: FileRead
title: OpenWarp Launch Modal UI view source
description: Read /Users/davec/Work/openwarp/app/src/workspace/view/openwarp_launch_modal/view.rs
resource: agentmemory://observation/obs_mucimtlc_7f40c6b2d56e
tags: ["Rust UI framework", "modal component", "warpui", "ActionButtonTheme", "fixed key bindings", "FeatureItem list", "fileread"]
timestamp: 2026-09-22T10:12:52.174855+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Read the Rust source for the OpenWarp Launch Modal, an onboarding/feature announcement modal in the Warp workspace view layer. The file defines UI layout constants, feature items with inline hyperlinks, modal action/event enums, escape-key binding registration, and a close button theme. This matters as it shows the modal UI pattern and theming integration used in the openwarp codebase.

## Facts
- File defines modal UI constants: MODAL_WIDTH=420.0, HERO_HEIGHT=92.0, HERO_IMAGE_PATH="async/png/onboarding/openwarp_launch_banner.png"
- External URLs referenced: REPO_URL (github.com/warpdotdev/warp), CONTRIBUTING_URL, OZ_URL (oz.warp.dev)
- Defines InlineLink and FeatureItem structs with a FEATURE_ITEMS array describing open source contribution, Oz orchestration, and auto open-weights model features
- init() registers a fixed Escape key binding mapped to OpenWarpLaunchModalAction::Close
- Enums: OpenWarpLaunchModalAction { Close, VisitRepo } and OpenWarpLaunchModalEvent { Close }
- CloseButtonTheme implements ActionButtonTheme with hover-state background using PhenomenonStyle::modal_close_button_hover()
- Imports from warpui elements (Container, Flex, Stack, FormattedTextElement, HighlightedHyperlink, etc.) and warp_core theme modules

## Concepts
- Rust UI framework
- modal component
- warpui
- ActionButtonTheme
- fixed key bindings
- FeatureItem list

## Files
- `/Users/davec/Work/openwarp/app/src/workspace/view/openwarp_launch_modal/view.rs`

_Importance: 5 · Confidence: 1_
