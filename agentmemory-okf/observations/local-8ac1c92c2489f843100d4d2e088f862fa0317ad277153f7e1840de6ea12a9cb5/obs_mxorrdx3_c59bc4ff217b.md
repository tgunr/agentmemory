---
type: CommandRun
title: Search for OpenWarp environment configuration
description: Scanning shell configs, launch agents, and cargo settings
resource: agentmemory://observation/obs_mxorrdx3_c59bc4ff217b
tags: ["Cargo configuration", "macOS deployment target", "Rust symbol mangling", "WASM web_sys", "commandrun"]
timestamp: 2026-12-15T14:00:42.807697+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The agent attempted to locate all environmental references to 'OpenWarp' across shell profiles, launch agents, and Cargo configurations. While no shell-level environment variables were found, the Cargo configuration reveals specific build targets and flags used for the OpenWarp project.

## Facts
- No shell profile or LaunchAgent files contain 'sources/OpenWarp'.
- Cargo config sets MACOSX_DEPLOYMENT_TARGET to "10.14".
- Rust flags include symbol-mangling-version=v0 and headerpad_max_install_names for macOS.
- WASM target is configured with web_sys_unstable_apis.

## Concepts
- Cargo configuration
- macOS deployment target
- Rust symbol mangling
- WASM web_sys

## Files
- `~/.cargo/config.toml`
- `~/work/OpenWarp/.cargo/*`

_Importance: 4 · Confidence: 1_
