---
type: Search
title: Bundle script cargo build and FEATURES configuration
description: Searched script/macos/bundle for cargo build, RELEASE_CHANNEL, and FEATURES usage
resource: agentmemory://observation/obs_mudvttxg_f1526d1af6e7
tags: ["shell script feature flags", "cargo build --features", "macOS bundle scripting", "search"]
timestamp: 2026-09-23T09:10:00.385660+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A search_files call found 19 matches in the macOS bundle script for cargo build invocations and feature/channel configuration. The script configures RELEASE_CHANNEL and FEATURES dynamically, appending various feature flags like agent_mode_debug, jemalloc_pprof, heap_usage_tracking, and standalone before invoking cargo build with --features.

## Facts
- File searched: /Users/davec/Work/openwarp/script/macos/bundle
- Pattern matched: cargo (build|rustc)|WARP_CHANNEL|RELEASE_CHANNEL=|FEATURES=
- Total matches: 19 across one file
- Line 216 sets RELEASE_CHANNEL="dev"; line 217 sets FEATURES="release_bundle,cocoa_sentry,extern_plist"
- Line 305 assigns RELEASE_CHANNEL=$2; line 332 appends $2 to FEATURES
- Lines 395-437 append agent_mode_debug, jemalloc_pprof, heap_usage_tracking, warp_control_cli, preview_channel to FEATURES
- Lines 499-520 handle standalone, voice_input, crash_reporting, gui, nld_classifier_v3, nld_heuristic_v2 features
- cargo build commands appear at lines 645, 782, and 833 using --features flags

## Concepts
- shell script feature flags
- cargo build --features
- macOS bundle scripting

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 3 · Confidence: 1_
