---
type: CommandRun
title: Inspect run script and install_channel_config script
description: Examining build/environment setup scripts in OpenWarp
resource: agentmemory://observation/obs_mxos5qto_8ccd77cc2a4e
tags: ["bash argument parsing", "cargo install", "git revision pinning", "environment configuration", "commandrun"]
timestamp: 2026-12-15T14:11:52.716533+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 5
confidence: 1
---
# Summary

The user inspected the core execution and installation scripts. These scripts manage the environment configuration and ensure the build uses a specific, pinned version of the channel configuration tool via cargo.

## Facts
- script/run determines WARP_BIN_NAME and WARP_CHANNEL based on the presence of warp-channel-config.
- script/run handles argument parsing for features, host-id, and MAC_ARGS.
- script/install_channel_config pins the warp_channel_config binary to a specific git revision (e6140c3850df629c8e75a8cfecb9bdcd5df7f946).
- install_channel_config uses cargo install from a specific git repository.

## Concepts
- bash argument parsing
- cargo install
- git revision pinning
- environment configuration

## Files
- `script/run`
- `script/install_channel_config`

_Importance: 5 · Confidence: 1_
