---
type: CommandRun
title: macOS bundle script CARGO_PROFILE selection logic
description: Read lines 370-392 of script/macos/bundle in openwarp repo
resource: agentmemory://observation/obs_mudulkzz_8e25ec9770f0
tags: ["shell script build logic", "Cargo build profiles", "macOS app bundling", "openwarp", "commandrun"]
timestamp: 2026-09-23T08:35:35.947709+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Inspected lines 370-392 of the macOS bundling script to understand how Cargo profiles are selected for different build artifacts (tui, cli, warpctrl) and how the target profile directory and bundle identifier are derived. The logic distinguishes debug vs release profiles and sets local channel defaults for WARP_BIN and BUNDLE_ID.

## Facts
- script/macos/bundle lines 370-392 set CARGO_PROFILE based on ARTIFACT type and release channel
- CLI and warpctrl artifacts use release-cli or release-cli-debug_assertions profiles
- TUI artifacts use release-tui profile; other artifacts use release-lto or release-lto-debug_assertions
- TARGET_PROFILE_DIR defaults to CARGO_PROFILE, but becomes "debug" if CARGO_PROFILE equals "dev"
- When RELEASE_CHANNEL is "local", WARP_BIN is "warp" and BUNDLE_ID is "dev.warp.Warp-Local"

## Concepts
- shell script build logic
- Cargo build profiles
- macOS app bundling
- openwarp

## Files
- `script/macos/bundle`

_Importance: 5 · Confidence: 1_
