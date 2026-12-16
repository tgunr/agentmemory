---
type: Search
title: Search for microphone and input mode logic
description: Grep for audio, microphone, and input mode patterns in Rust files
resource: agentmemory://observation/obs_mxos720q_1ab3778fdb3c
tags: ["microphone authorization", "input mode switching", "Rust keybindings", "windowless microphone access", "search"]
timestamp: 2026-12-15T14:12:53.882898+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The user performed a codebase-wide grep to identify where microphone permissions and input mode switching (agent vs terminal) are implemented. This helps locate the core logic for audio handling and UI input state management.

## Facts
- Microphone access is per-device and not synced to cloud in app/src/settings/ai.rs
- app/src/lib.rs enables windowless microphone access queries via app_builder.enable_windowless_microphone_access_query()
- Input modes (agent vs terminal) are managed in app/src/terminal/keys.rs and app/src/workspace/view.rs
- Keybindings for switching input modes are defined in app/src/terminal/keys.rs

## Concepts
- microphone authorization
- input mode switching
- Rust keybindings
- windowless microphone access

## Files
- `app/src/settings/ai.rs`
- `app/src/auth/auth_view_body.rs`
- `app/src/lib.rs`
- `app/src/workspace/view.rs`
- `app/src/terminal/keys.rs`
- `app/src/terminal/input/decorations.rs`

_Importance: 4 · Confidence: 1_
