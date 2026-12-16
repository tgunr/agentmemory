---
type: CommandRun
title: Inspect macOS OSS build recipe
description: Analyzing script/macos/bundle for OSS channel configuration
resource: agentmemory://observation/obs_mxoogahw_efedefeb445f
tags: ["cargo build profile", "release channel", "macOS deployment target", "OSS build recipe", "commandrun"]
timestamp: 2026-12-15T12:28:06.308732+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 5
confidence: 1
---
# Summary

The user executed a complex shell command to grep the macOS bundling script and inspect existing build artifacts. This was done to understand how the 'oss' release channel is configured, specifically regarding cargo profiles, binary names, and deployment targets.

## Facts
- MACOSX_DEPLOYMENT_TARGET is set to 10.14
- The 'oss' release channel sets WARP_BIN to 'warp-tui-oss'
- OSS builds use specific cargo profiles and features within the script/macos/bundle script
- OSS channel includes custom CLI_SCRIPT_PATH and WARPCTRL_COMMAND_NAME logic

## Concepts
- cargo build profile
- release channel
- macOS deployment target
- OSS build recipe

## Files
- `script/macos/bundle`
- `target/aarch64-apple-darwin/release-lto/warp-oss`

_Importance: 5 · Confidence: 1_
