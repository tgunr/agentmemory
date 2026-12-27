---
type: Search
title: Search for "dev.openwarp" references across repo
description: git grep on HEAD to find all usages of dev.openwarp identifier
resource: agentmemory://observation/obs_mudvzmzj_a4ba3d039b97
tags: ["AppId", "ChannelState", "application_name", "Windows registry", "search"]
timestamp: 2026-09-23T09:14:31.322633+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A git grep for "dev.openwarp" across the entire HEAD commit returned a single result located in a tech spec document. The spec references ChannelState::app_id() in crates/warp_core/src/channel/state.rs and proposes reusing application_name() for Windows registry naming. No source code directly references the literal string "dev.openwarp" outside this spec.

## Facts
- Only one match found in entire HEAD: specs/andy/CODE-1786/TECH.md at line 16
- Match references ChannelState::app_id() returning AppId values: dev.openwarp.OpenWarp, dev.warp.Warp, dev.warp.WarpPreview, dev.warp.WarpDev
- Spec proposes reusing application_name() for channel-specific registry value name on Windows

## Concepts
- AppId
- ChannelState
- application_name
- Windows registry

## Files
- `specs/andy/CODE-1786/TECH.md`
- `crates/warp_core/src/channel/state.rs`

_Importance: 3 · Confidence: 1_
