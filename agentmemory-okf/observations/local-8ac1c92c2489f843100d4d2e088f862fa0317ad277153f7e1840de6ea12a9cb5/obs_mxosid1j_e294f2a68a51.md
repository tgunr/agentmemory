---
type: file_edit
title: Update BUILD.md documentation
description: Removing outdated references to /Volumes directory
resource: agentmemory://observation/obs_mxosid1j_e294f2a68a51
tags: ["documentation update", "cargo registry", "build environment", "file_edit"]
timestamp: 2026-12-15T14:21:41.383548+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The documentation in BUILD.md was updated to remove obsolete references to deprecated external volume paths. This prevents confusion regarding build dependencies and source locations for Cargo/Rust.

## Facts
- Removed specific path references to `/Volumes/sources/OpenWarp` and `/Volumes/alpha/sources/OpenWarp`
- Clarified that the old SAMBA copy is no longer needed and the directory does not exist
- Confirmed `~/.cargo` sources are correctly located under `~/.cargo/registry`

## Concepts
- documentation update
- cargo registry
- build environment

## Files
- `/Users/davec/work/OpenWarp/BUILD.md`

_Importance: 3 · Confidence: 1_
