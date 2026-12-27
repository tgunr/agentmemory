---
type: Search
title: Search finds OpenWarpLaunchModal feature flag references
description: grep for "OpenWarp" in Warp codebase feature flag files
resource: agentmemory://observation/obs_mudula3r_8a42cec80dd8
tags: ["feature flag", "OpenWarpLaunchModal", "Rust enum variant", "search"]
timestamp: 2026-09-23T08:35:21.829096+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched for "OpenWarp" references in the Warp codebase and found the OpenWarpLaunchModal feature flag defined as an enum variant in crates/warp_features/src/lib.rs and referenced in app/src/features.rs. This indicates a feature flag for a launch modal announcing Warp going open-source.

## Facts
- FeatureFlag::OpenWarpLaunchModal found at app/src/features.rs:419
- crates/warp_features/src/lib.rs:678 documents OpenWarp launch modal announcing Warp going open-source
- crates/warp_features/src/lib.rs:680 defines OpenWarpLaunchModal enum variant
- Command ran in /Users/davec/Work/openwarp with exit code 0

## Concepts
- feature flag
- OpenWarpLaunchModal
- Rust enum variant

## Files
- `app/src/features.rs`
- `crates/warp_features/src/lib.rs`

_Importance: 3 · Confidence: 1_
