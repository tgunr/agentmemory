---
type: CommandRun
title: Disk usage and filesystem capacity check
description: Checking build artifacts size and available disk space
resource: agentmemory://observation/obs_mxos3le4_c99289c82d9f
tags: ["disk usage", "filesystem capacity", "Rust target directory", "storage management", "commandrun"]
timestamp: 2026-12-15T14:10:12.364186+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 5
confidence: 1
---
# Summary

The user ran disk usage and filesystem commands to assess storage availability. The system is critically low on disk space, specifically on the Data partition, and the Rust target directory is consuming a significant amount of storage (119G in debug).

## Facts
- The 'target/debug' directory is consuming 119G.
- The '/System/Volumes/Data' partition is at 99% capacity with only 27Gi available.
- The 'target/release-lto' directory is 1.8G.
- The 'target/aarch64-apple-darwin' directory is 6.5G.

## Concepts
- disk usage
- filesystem capacity
- Rust target directory
- storage management

## Files
- `~/work/OpenWarp/target/debug`
- `~/work/OpenWarp/target/release-lto`
- `~/work/OpenWarp/target/aarch64-apple-darwin`

_Importance: 5 · Confidence: 1_
