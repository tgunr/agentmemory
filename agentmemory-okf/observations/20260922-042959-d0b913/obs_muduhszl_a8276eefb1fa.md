---
type: Search
title: OpenWarp references found across Rust codebase
description: grep for dev.openwarp/OpenWarp in openwarp project
resource: agentmemory://observation/obs_muduhszl_a8276eefb1fa
tags: ["OpenWarp", "feature flags", "Rust codebase exploration", "telemetry and crash reporting", "search"]
timestamp: 2026-09-23T08:32:39.679330+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Searched the openwarp codebase for OpenWarp references across Rust, TOML, JSON, and shell files. Found OpenWarpLaunchModal feature flag, OpenWarpDriveObjectSettings usage in integration tests, and OpenWarpDrive panel toggle action. Comments note OpenWarp builds ship with telemetry and crash reporting. Results span core crate, features crate, app source, and test files.

## Facts
- OpenWarpLaunchModal feature flag exists in crates/warp_features/src/lib.rs:680 and app/src/features.rs:419
- OpenWarpDriveObjectSettings used in integration testing workflow and notebook step files
- OpenWarpDrive action maps to "workspace:toggle_left_panel" in app/src/resource_center/mod.rs:114
- Comments indicate OpenWarp builds intentionally ship with telemetry events and crash reports (warp_core/src/channel/state.rs:194, 202)
- Matches found in 7 files: channel state, warp_features lib, app features, 2 integration test steps, resource center, launch config tests
- Command exit code 0, no errors

## Concepts
- OpenWarp
- feature flags
- Rust codebase exploration
- telemetry and crash reporting

## Files
- `./crates/warp_core/src/channel/state.rs`
- `./crates/warp_features/src/lib.rs`
- `./app/src/features.rs`
- `./app/src/integration_testing/workflow/step.rs`
- `./app/src/integration_testing/notebook/step.rs`
- `./app/src/resource_center/mod.rs`
- `./app/src/launch_configs/launch_config_tests.rs`

_Importance: 5 · Confidence: 1_
