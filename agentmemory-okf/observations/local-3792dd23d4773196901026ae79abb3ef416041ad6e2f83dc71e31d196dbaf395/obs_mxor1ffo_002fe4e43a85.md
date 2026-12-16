---
type: discovery
title: OpenWarp Build Toolchain Documentation
description: Detailed build environment configuration for davec's mini
resource: agentmemory://observation/obs_mxor1ffo_002fe4e43a85
tags: ["Rust toolchain management", "macOS Metal Toolchain", "Cargo target directory", "Ad-hoc code signing", "Build environment configuration", "discovery"]
timestamp: 2026-12-15T13:40:31.716294+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 7
confidence: 1
---
# Summary

A comprehensive build guide was created for the OpenWarp toolchain on macOS. It addresses critical path issues like Rust version shadowing, missing Metal toolchains, and severe disk space constraints.

## Facts
- Rust version 1.100.1 is pinned via rust-toolchain.toml; Homebrew's rust (1.98.1) is bypassed using ~/.local/bin symlinks.
- Metal Toolchain must be manually installed via 'xcodebuild -downloadComponent MetalToolchain' for warpui builds.
- Internal disk space is critical; target/ directory consumes ~127 GB.
- WARP_SKIP_COMMON_SKILLS_INSTALL=1 is required for headless builds to prevent stalling.
- Local builds currently use ad-hoc signing (--sign -) due to missing Apple Development cert.

## Concepts
- Rust toolchain management
- macOS Metal Toolchain
- Cargo target directory
- Ad-hoc code signing
- Build environment configuration

## Files
- `~/Work/OpenWarp/rust-toolchain.toml`
- `~/Work/OpenWarp/crates/warpui/build.rs`
- `~/Work/OpenWarp/script/run`

_Importance: 7 · Confidence: 1_
