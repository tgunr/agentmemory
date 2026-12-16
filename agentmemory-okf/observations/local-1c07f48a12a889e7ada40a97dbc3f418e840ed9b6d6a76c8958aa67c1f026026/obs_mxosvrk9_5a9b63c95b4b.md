---
type: FileRead
title: Read BUILD.md
description: Documentation for local OpenWarp development and build processes
resource: agentmemory://observation/obs_mxosvrk9_5a9b63c95b4b
tags: ["Rust build process", "macOS app bundling", "ad-hoc signing", "cargo features", "fileread"]
timestamp: 2026-12-15T14:32:06.729249+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 3
confidence: 1
---
# Summary

The user read the BUILD.md file to understand how to set up, build, and run the OpenWarp project locally. It outlines specific Rust toolchain requirements and the custom scripts used for bootstrapping and running the application.

## Facts
- Canonical source checkout: `~/work/OpenWarp`
- Prerequisites: Rust toolchain (cargo 1.100.1), jq, Xcode command line tools
- Build command: `cargo build --bin warp-oss --features gui`
- Bootstrap script: `./script/bootstrap`
- Run command: `./script/run` (optionally uses `WARP_SKIP_COMMON_SKILLS_INSTALL=1`)
- The app is ad-hoc signed by `script/macos/run`

## Concepts
- Rust build process
- macOS app bundling
- ad-hoc signing
- cargo features

## Files
- `/Users/davec/Work/OpenWarp/BUILD.md`

_Importance: 3 · Confidence: 1_
