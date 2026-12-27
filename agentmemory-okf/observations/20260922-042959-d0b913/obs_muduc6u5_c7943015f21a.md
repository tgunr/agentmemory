---
type: CommandRun
title: Grep for 'oss' in macOS bundle script
description: Searched script/macos/bundle for oss references in openwarp project
resource: agentmemory://observation/obs_muduc6u5_c7943015f21a
tags: ["release channel", "macOS bundle script", "oss (open source) channel", "warp binary naming", "commandrun"]
timestamp: 2026-09-23T08:28:17.690746+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Searched the macOS bundle script for 'oss' references to understand how the open-source release channel is handled. The script treats 'oss' as a distinct release channel alongside local, dev, preview, and stable, configuring specific binary names (warp-oss, warp-tui-oss, warpctrl-oss) and paths when that channel is selected.

## Facts
- Ran grep -n 'oss' on /Users/davec/Work/openwarp/script/macos/bundle via hermes_tools terminal
- Exit code 0, output length 560 bytes
- 'oss' found at lines 302, 430, 431, 434, 511, 515, 724, 725, 749, 750, 948
- Line 302: comment lists release channels: local, dev, preview, stable, oss
- Lines 430-434: when RELEASE_CHANNEL=oss, sets WARP_BIN="warp-oss" and WARP_SCHEME_NAME="warposs"
- Lines 511, 515: oss case sets WARP_BIN="warp-tui-oss"; condition checks RELEASE_CHANNEL != oss
- Lines 724-725, 749-750: oss channel sets CLI_SCRIPT_PATH to bin/warp-oss and WARPCTRL_COMMAND_NAME to warpctrl-oss
- Line 948: comment about stapling notarization tickets to standalone binaries

## Concepts
- release channel
- macOS bundle script
- oss (open source) channel
- warp binary naming

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 4 · Confidence: 1_
