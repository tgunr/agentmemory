---
type: CommandRun
title: Explore script directory and examine run script
description: Listing script contents and inspecting the head of script/run
resource: agentmemory://observation/obs_mxoq31no_6324c59ce163
tags: ["cross-platform build entrypoint", "bash scripting", "environment variable mapping", "macOS app bundling", "commandrun"]
timestamp: 2026-12-15T13:13:47.556879+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The user inspected the `script/` directory to understand the project's build and execution workflow. The `script/run` script was analyzed, revealing it acts as a wrapper that abstracts platform-specific build logic and environment configuration.

## Facts
- The `script/` directory contains various automation scripts including `macos`, `linux`, `windows`, and several installation/deploy scripts.
- `script/run` is a cross-platform entrypoint that handles environment setup, channel detection (local vs OSS), and argument parsing.
- On macOS, `script/run` delegates to `./script/macos/run` to handle `.app` bundle logic, code signing, and plist updates.
- The script manages `FEATURES`, `WARP_CHANNEL`, and handles specific flags like `--features`, `--host-id`, and `--install-common-skills`.

## Concepts
- cross-platform build entrypoint
- bash scripting
- environment variable mapping
- macOS app bundling

## Files
- `~/Work/OpenWarp/script/run`
- `~/Work/OpenWarp/script/`

_Importance: 5 · Confidence: 1_
