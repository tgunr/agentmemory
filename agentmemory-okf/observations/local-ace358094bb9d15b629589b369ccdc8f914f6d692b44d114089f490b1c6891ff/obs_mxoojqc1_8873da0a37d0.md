---
type: discovery
title: OpenWarp Project Environment Discovery
description: Comprehensive build metadata and environment caveats for OpenWarp/WarpOss
resource: agentmemory://observation/obs_mxoojqc1_8873da0a37d0
tags: ["Rust toolchain management", "macOS deployment target", "git lfs", "Homebrew dependency management", "cargo bundle", "discovery"]
timestamp: 2026-12-15T12:30:46.801680+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 7
confidence: 1
---
# Summary

Extracted detailed build environment metadata including dependencies, toolchains, and critical warnings regarding the difference between the OpenWarp customization and the base WarpOss build. This provides the necessary context for future development and troubleshooting in this specific repository.

## Facts
- Current checkout (~/.Work/OpenWarp) lacks OpenWarp customizations; building here results in WarpOss without Providers sidebar.
- Missing brew dependencies: shellcheck, docker.
- Rust toolchain: 1.100.1 (via rustup), though Homebrew rustc (1.98.1) may shadow it in PATH.
- macOS deployment target is set to 10.14.
- Requires git lfs pull for 7 assets (Windows .pdb, ONNX model).
- Build commands: ./script/run (dev) and ./script/run --release (release).

## Concepts
- Rust toolchain management
- macOS deployment target
- git lfs
- Homebrew dependency management
- cargo bundle

## Files
- `~/Work/OpenWarp`
- `.cargo/config.toml`
- `rust-toolchain.toml`
- `script/run`

_Importance: 7 · Confidence: 1_
