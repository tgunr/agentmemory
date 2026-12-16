---
type: task
title: OpenWarp final build and launch verification
description: Verification of OSS channel build and CLI functionality
resource: agentmemory://observation/obs_mxota1iv_d131c7ea0f03
tags: ["ad-hoc signing", "macOS keychain ACL", "OSS channel", "smoke testing", "bundle id", "task"]
timestamp: 2026-12-15T14:43:12.823535+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 5
confidence: 1
---
# Summary

The OpenWarp OSS build and launch process was verified. The binary is running stably, though ad-hoc signing causes repetitive keychain permission prompts, and disk space is critically low for large rebuilds.

## Facts
- Build successful for bundle id `dev.warp.WarpOss` (OSS channel)
- Artifacts: `target/debug/bundle/osx/WarpOss.app` and `target/debug/bundle/dmg/WarpOss.dmg`
- CLI smoke tests (`--help`, `--version`, `completions`, `dump-settings-schema`) all passed with exit 0
- Account-dependent commands (`whoami`, `mcp list`) correctly report "not logged in" for OSS build
- Ad-hoc signing causes macOS keychain ACL prompts on every rebuild, hindering automated testing
- `target/` directory is ~127 GB, leaving little headroom on the 13 GiB free disk

## Concepts
- ad-hoc signing
- macOS keychain ACL
- OSS channel
- smoke testing
- bundle id

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app`
- `~/Work/OpenWarp/target/debug/bundle/dmg/WarpOss.dmg`
- `~/Work/OpenWarp/skills-lock.json`
- `~/Work/OpenWarp/BUILD.md`

_Importance: 5 · Confidence: 1_
