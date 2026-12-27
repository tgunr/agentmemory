---
type: CommandRun
title: Git grep finds dev.openwarp AppId references in specs doc
description: Searched openwarp repo for dev.openwarp pattern, found ChannelState::app_id documentation
resource: agentmemory://observation/obs_mudus24z_d0fc8fec6270
tags: ["git grep", "AppId", "channel state", "Windows registry", "application_name()", "commandrun"]
timestamp: 2026-09-23T08:40:38.094895+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The terminal searched the openwarp repository for references to dev.openwarp using git grep. The search found documentation in specs/andy/CODE-1786/TECH.md describing ChannelState::app_id(), which returns AppId values like dev.openwarp.OpenWarp and suggests reusing application_name() for Windows registry value names. This is routine discovery of existing code patterns rather than a change.

## Facts
- Command ran from /Users/davec/Work/openwarp using git grep -n "dev\\.openwarp" | head -5
- Match found in specs/andy/CODE-1786/TECH.md line 16
- ChannelState::app_id() returns current channel's AppId at crates/warp_core/src/channel/state.rs:119-125
- Example AppId values: dev.openwarp.OpenWarp, dev.warp.Warp, dev.warp.WarpPreview, dev.warp.WarpDev
- Doc suggests reusing application_name() for channel-specific registry value name on Windows
- Exit code: 0, no error

## Concepts
- git grep
- AppId
- channel state
- Windows registry
- application_name()

## Files
- `specs/andy/CODE-1786/TECH.md`
- `crates/warp_core/src/channel/state.rs`

_Importance: 3 · Confidence: 1_
