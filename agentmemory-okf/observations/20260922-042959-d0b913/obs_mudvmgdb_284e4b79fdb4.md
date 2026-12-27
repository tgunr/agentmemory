---
type: Search
title: Cargo build/bundle config found in macOS bundle script
description: Searched pattern cargo (build|bundle)|FEATURES|PROFILE in /Users/davec/Work/openwarp/script/macos/bundle
resource: agentmemory://observation/obs_mudvmgdb_284e4b79fdb4
tags: ["cargo bundle", "macOS app bundling", "CARGO_PROFILE", "cargo feature flags", "universal binary build", "search"]
timestamp: 2026-09-23T09:04:16.222600+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A file search returned 50 matches in the macOS bundle script, revealing how FEATURES and CARGO_PROFILE are configured for different build channels and how cargo check/cargo bundle are invoked. The script supports multiple release profiles (tui, cli, lto) with optional debug assertions, feature-gated debugging tools, and produces universal binaries with DSYM files for both Intel and ARM architectures.

## Facts
- Total matches: 50 in the bundle script
- Default FEATURES at line 217: release_bundle,cocoa_sentry,extern_plist
- CARGO_PROFILE values include: dev, release-tui, release-cli, release-lto, and debug-assertion variants
- dev profile maps TARGET_PROFILE_DIR to "debug"; others use the profile name directly
- Feature flags vary by build mode: agent_mode_debug, jemalloc_pprof, heap_usage_tracking, warp_control_cli, preview_channel, standalone, gui, nld_classifier_v3, nld_heuristic_v2, voice_input, crash_reporting
- cargo check and cargo bundle commands use --profile, --bin, --target, and --features flags
- Build output goes to target/$TARGET/$TARGET_PROFILE_DIR/bundle/osx and target/$TARGET/$TARGET_PROFILE_DIR/$WARP_BIN
- DSYM files are generated for both Intel and ARM targets and copied during bundling

## Concepts
- cargo bundle
- macOS app bundling
- CARGO_PROFILE
- cargo feature flags
- universal binary build

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 5 · Confidence: 1_
