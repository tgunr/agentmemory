---
type: Search
title: Grep cargo build commands in macOS bundle script
description: Searched script/macos/bundle for cargo build/bundle/check with --features and --profile flags
resource: agentmemory://observation/obs_muduy00x_dd3180f85411
tags: ["cargo build", "cargo bundle", "macOS app bundling", "cargo feature flags", "search"]
timestamp: 2026-09-23T08:45:15.294029+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A grep search in script/macos/bundle identified all cargo build/bundle/check invocations and their feature/profile flag usage. The script consistently parameterizes profile, features, target, and binary via shell environment variables, indicating a configurable macOS app packaging workflow.

## Facts
- Working directory: /Users/davec/Work/openwarp
- File searched: script/macos/bundle
- Matched lines: 329, 398, 412, 542, 544, 546, 577, 645, 782, 833
- Commands found include cargo check, cargo bundle, and cargo build
- All cargo invocations use --profile \"$CARGO_PROFILE\" and --features \"$FEATURES\" or \"$WARP_TUI_FEATURES\"
- Targets referenced: $DEFAULT_TARGET and $ADDITIONAL_TARGET
- Binary referenced: $WARP_BIN

## Concepts
- cargo build
- cargo bundle
- macOS app bundling
- cargo feature flags

## Files
- `script/macos/bundle`

_Importance: 3 · Confidence: 1_
