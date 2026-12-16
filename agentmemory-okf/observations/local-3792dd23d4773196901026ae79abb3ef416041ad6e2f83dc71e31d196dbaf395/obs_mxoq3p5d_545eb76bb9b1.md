---
type: CommandRun
title: Inspect build dependency installation scripts
description: Examining cargo and macOS specific build dependency setup
resource: agentmemory://observation/obs_mxoq3p5d_545eb76bb9b1
tags: ["cargo-binstall", "diesel_cli", "macOS build dependencies", "MetalToolchain", "bash script", "commandrun"]
timestamp: 2026-12-15T13:14:18.001302+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 4
confidence: 1
---
# Summary

The user inspected the build dependency scripts for the OpenWarp project. These scripts handle platform-agnostic cargo dependencies via binstall and macOS-specific requirements like the Metal toolchain.

## Facts
- script/install_cargo_build_deps uses cargo-binstall to install diesel_cli
- The script skips internal channel config installation if repo access is missing
- On macOS (Darwin), it triggers script/macos/install_build_deps
- script/macos/install_build_deps runs xcodebuild -downloadComponent MetalToolchain

## Concepts
- cargo-binstall
- diesel_cli
- macOS build dependencies
- MetalToolchain
- bash script

## Files
- `~/Work/OpenWarp/script/install_cargo_build_deps`
- `~/Work/OpenWarp/script/macos/install_build_deps`

_Importance: 4 · Confidence: 1_
