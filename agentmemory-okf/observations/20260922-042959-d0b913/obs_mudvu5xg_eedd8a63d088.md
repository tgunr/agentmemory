---
type: FileRead
title: Read macOS bundle script artifact configuration
description: Lines 490-529 of /Users/davec/Work/openwarp/script/macos/bundle
resource: agentmemory://observation/obs_mudvu5xg_eedd8a63d088
tags: ["macOS bundle script", "Rust cargo features", "universal binary", "fileread"]
timestamp: 2026-09-23T09:10:15.937554+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

The inspected section configures build behavior by artifact type before resolving universal-binary execution capability. CLI/TUI artifacts are headless or standalone, while app builds include GUI and classifier features.

## Facts
- cli and warpctrl disable universal binaries and post-bundle opening, and add the `standalone` feature
- tui uses the separate `warp_tui` crate with channel-specific binary names and features `release_bundle,standalone,voice_input`, plus `crash_reporting` except for oss
- app adds `gui,nld_classifier_v3,nld_heuristic_v2` features
- `CAN_EXECUTE_DEFAULT_TARGET` defaults true and becomes false for non-universal x86_64 hosts targeting ARM

## Concepts
- macOS bundle script
- Rust cargo features
- universal binary

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 2 · Confidence: 1_
