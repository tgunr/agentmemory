---
type: CommandRun
title: Grep search for OpenWarp references in Rust codebase
description: Searched /Users/davec/Work/openwarp for OpenWarp|dev.openwarp in source/config files
resource: agentmemory://observation/obs_mudud1zo_897303c9bd33
tags: ["OpenWarp", "feature flag", "Rust codebase", "open-source launch modal", "commandrun"]
timestamp: 2026-09-23T08:28:58.062454+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A code search was run to locate OpenWarp-related references across the openwarp repository. Results show OpenWarp is tied to a launch modal feature flag announcing Warp's open-source release, an OpenWarpDrive resource panel action, and OpenWarpDriveObjectSettings used in testing and cloud object code. This establishes where OpenWarp branding and functionality live in the codebase.

## Facts
- Executed via hermes_tools.terminal with 120s timeout; took 19.41s on a reused remote kernel
- Found OpenWarp references in ./crates/warp_core/src/channel/state.rs (telemetry/crash report comments)
- Found FeatureFlag::OpenWarpLaunchModal in ./crates/warp_features/src/lib.rs and ./app/src/features.rs (announces Warp going open-source)
- OpenWarpDriveObjectSettings used across integration testing, launch configs, and cloud_object modules
- OpenWarpDrive action maps to "workspace:toggle_left_panel" in ./app/src/resource_center/mod.rs
- Search excluded ./target directory and covered .rs, .toml, .sh, .json files

## Concepts
- OpenWarp
- feature flag
- Rust codebase
- open-source launch modal

## Files
- `./crates/warp_core/src/channel/state.rs`
- `./crates/warp_features/src/lib.rs`
- `./app/src/features.rs`
- `./app/src/integration_testing/workflow/step.rs`
- `./app/src/integration_testing/notebook/step.rs`
- `./app/src/resource_center/mod.rs`
- `./app/src/launch_configs/launch_config_tests.rs`
- `./app/src/cloud_object/mod.rs`

_Importance: 5 · Confidence: 1_
