---
type: discovery
title: Locate OpenWarp Application Support and State Databases
description: Exploring file system structure for Warp-related applications
resource: agentmemory://observation/obs_mxosdbde_53addeea33e6
tags: ["macOS Application Support", "SQLite database", "Group Containers", "sandboxing", "discovery"]
timestamp: 2026-12-15T14:17:45.938167+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The user searched for application support directories and SQLite state databases associated with OpenWarp and Warp. This identified the specific paths for the OpenWarp configuration and its SQLite database within the Group Containers sandbox.

## Facts
- OpenWarp Application Support directory: ~/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.openwarp.OpenWarp
- OpenWarp SQLite database: ~/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite
- Other Warp variants found: Warp-Stable, Warp-Preview, and WarpOss

## Concepts
- macOS Application Support
- SQLite database
- Group Containers
- sandboxing

## Files
- `~/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`

_Importance: 4 · Confidence: 1_
