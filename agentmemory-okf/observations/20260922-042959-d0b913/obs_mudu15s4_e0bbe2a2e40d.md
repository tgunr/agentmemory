---
type: CommandRun
title: Probed OpenWarp rebrand references and bundle script env vars
description: Ran grep and git log queries in /Users/davec/Work/openwarp, saved results to /tmp/hermes-rebrand-probe.txt
resource: agentmemory://observation/obs_mudu15s4_e0bbe2a2e40d
tags: ["feature flag", "bundle script", "macOS app bundling", "release channel", "git log", "code grep", "commandrun"]
timestamp: 2026-09-23T08:19:43.079097+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran a repo-wide probe for OpenWarp references and bundle script configuration to support a rebrand effort. Found OpenWarpLaunchModal feature flag, OpenWarpDrive integration across app modules, historical git commits about Factories/Agent rebranding, and bundle script env var overrides for app names and bundle IDs across release channels. Confirmed the bundle script does not reference OPENWARP vars.

## Facts
- Repo path: /Users/davec/Work/openwarp
- OpenWarp appears in crates/warp_core/src/channel/state.rs (telemetry comments), crates/warp_features/src/lib.rs (OpenWarpLaunchModal feature flag), app/src/features.rs, and multiple app/src integration test / launch config / cloud object files referencing OpenWarpDrive and OpenWarpDriveObjectSettings
- Git log openwarp mentions include commits about Factories launch modal, Oz Agent rename to Warp Agent, Warp Agent CLI launch modal, and Oz armadillo icon replacement
- script/macos/bundle env overrides: RELEASE_CHANNEL=dev; BUNDLE_ID/WARP_APP_NAME pairs for dev (dev.warp.Warp-Local / WarpLocal), dev channel (dev.warp.Warp-Dev / WarpDev), preview (dev.warp.Warp-Preview / WarpPreview), stable (dev.warp.Warp-Stable / Warp), oss (dev.warp.WarpOss / WarpOss)
- Bundle script does not read any OPENWARP or openwarp variable
- Command output saved to /tmp/hermes-rebrand-probe.txt, exit code 0

## Concepts
- feature flag
- bundle script
- macOS app bundling
- release channel
- git log
- code grep

## Files
- `/Users/davec/Work/openwarp`
- `/tmp/hermes-rebrand-probe.txt`
- `script/macos/bundle`
- `crates/warp_features/src/lib.rs`
- `crates/warp_core/src/channel/state.rs`
- `app/src/features.rs`

_Importance: 5 · Confidence: 1_
