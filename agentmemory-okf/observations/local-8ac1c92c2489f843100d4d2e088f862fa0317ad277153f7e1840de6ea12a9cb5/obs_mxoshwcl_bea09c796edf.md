---
type: file_write
title: Create BUILD.md documentation
description: Documentation for local development of OpenWarp
resource: agentmemory://observation/obs_mxoshwcl_bea09c796edf
tags: ["Rust toolchain", "macOS app bundling", "incremental builds", "feature flags", "file_write"]
timestamp: 2026-12-15T14:21:19.749936+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 5
confidence: 1
---
# Summary

Created a comprehensive BUILD.md file to document the local development, build, and execution process for OpenWarp. It details prerequisites, specific cargo commands, and how to bundle and run the application on macOS.

## Facts
- Canonical source path is ~/work/OpenWarp
- Requires Rust toolchain (cargo 1.100.1), jq, and Xcode command line tools
- Build command: cargo build --bin warp-oss --features gui
- Running requires ./script/run; can skip common-skills install with WARP_SKIP_COMMON_SKILLS_INSTALL=1
- The binary warp-oss is built for the oss channel because warp-channel-config is missing

## Concepts
- Rust toolchain
- macOS app bundling
- incremental builds
- feature flags

## Files
- `/Users/davec/work/OpenWarp/BUILD.md`

_Importance: 5 · Confidence: 1_
