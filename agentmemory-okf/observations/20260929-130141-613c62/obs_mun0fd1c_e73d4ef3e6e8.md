---
type: CommandRun
title: Inspected script/run entrypoint in OpenWarp repo
description: cat script/run in ~/Desktop/OpenWarp
resource: agentmemory://observation/obs_mun0fd1c_e73d4ef3e6e8
tags: ["Warp build entrypoint", "script/run", "cargo run", "channel config", "common skills installation", "commandrun"]
timestamp: 2026-09-29T18:28:38.972856+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 4
confidence: 1
---
# Summary

The agent read script/run in the OpenWarp repository to understand the local build launch process. The script serves as a cross-platform entrypoint that configures channel settings, installs common skills, parses shared arguments, and delegates to platform-specific scripts or cargo run depending on the OS.

## Facts
- script/run is a bash entrypoint for running local Warp builds cross-platform
- On macOS delegates to ./script/macos/run; on Linux/Windows invokes cargo run directly
- Defaults: FEATURES="gui", INSTALL_COMMON_SKILLS=1, FORCE_COMMON_SKILLS=0
- Detects warp-channel-config on PATH to set WARP_CHANNEL=local vs oss and WARP_BIN_NAME
- Parses --features, --host-id, --install-common-skills, --release, --profile, and -- args
- Runs ./script/install_channel_config and ./script/resolve_common_skills conditionally
- Removed cargo features were replaced by environment variables read by warp-channel-config

## Concepts
- Warp build entrypoint
- script/run
- cargo run
- channel config
- common skills installation

## Files
- `~/Desktop/OpenWarp/script/run`

_Importance: 4 · Confidence: 1_
