---
type: CommandRun
title: Git grep for dev.openwarp references in HEAD
description: Ran git grep to find dev.openwarp string references in repository HEAD
resource: agentmemory://observation/obs_muduyp2a_f3f17212aa2e
tags: ["git grep", "AppId", "ChannelState", "Windows registry", "warp_core", "commandrun"]
timestamp: 2026-09-23T08:45:47.743818+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal command searched the git HEAD for occurrences of "dev.openwarp" and found one match in a technical specification document. The match references ChannelState::app_id() in the warp_core channel state module, which returns bundle identifiers like dev.openwarp.OpenWarp, and suggests reusing application_name() for Windows registry value naming.

## Facts
- Command executed: git grep -n "dev\.openwarp" HEAD | head -5
- Match found in specs/andy/CODE-1786/TECH.md line 16
- Reference points to warp_core/src/channel/state.rs:119-125, line 40
- ChannelState::app_id() returns AppId values including dev.openwarp.OpenWarp, dev.warp.Warp, dev.warp.WarpPreview, dev.warp.WarpDev
- Suggests reusing application_name() for channel-specific registry value name on Windows

## Concepts
- git grep
- AppId
- ChannelState
- Windows registry
- warp_core

## Files
- `specs/andy/CODE-1786/TECH.md`
- `crates/warp_core/src/channel/state.rs`

_Importance: 3 · Confidence: 1_
