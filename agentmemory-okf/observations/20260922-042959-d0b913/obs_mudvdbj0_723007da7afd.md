---
type: Search
title: Search for OpenWarp references in codebase
description: git grep for OpenWarp in HEAD across two source files
resource: agentmemory://observation/obs_mudvdbj0_723007da7afd
tags: ["git grep code search", "feature flags", "telemetry and crash reporting", "search"]
timestamp: 2026-09-23T08:57:10.043426+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A git grep search was performed for the string "OpenWarp" in HEAD across app/src/features.rs and crates/warp_core/src/channel/state.rs. The search found a feature flag enum variant OpenWarpLaunchModal and two documentation comments referencing OpenWarp builds in the context of telemetry and crash reporting. This helps identify where OpenWarp-specific build configuration appears in the codebase.

## Facts
- app/src/features.rs line 419: FeatureFlag::OpenWarpLaunchModal
- crates/warp_core/src/channel/state.rs line 194: comment about telemetry events, builds like OpenWarp intentionally ship with
- crates/warp_core/src/channel/state.rs line 202: comment about crash reports, builds like OpenWarp intentionally ship with
- Command exited with code 0, no errors

## Concepts
- git grep code search
- feature flags
- telemetry and crash reporting

## Files
- `app/src/features.rs`
- `crates/warp_core/src/channel/state.rs`

_Importance: 2 · Confidence: 1_
