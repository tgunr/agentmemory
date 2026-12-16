---
type: CommandRun
title: Audit unused env var and disk space availability
description: Checking WARP_LOCAL_SKIP_METAL usage and target directory capacity
resource: agentmemory://observation/obs_mxor0szy_c48b15d89f2c
tags: ["environment variables", "cargo target directory", "disk space management", "build.rs", "commandrun"]
timestamp: 2026-12-15T13:40:02.638094+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 3
confidence: 1
---
# Summary

The agent ran a diagnostic command to find remnants of an unnecessary environment variable and assessed disk space. It confirmed the variable is still in the build script and verified that an external drive is available to mitigate local storage pressure from build artifacts.

## Facts
- WARP_LOCAL_SKIP_METAL is still referenced in crates/warpui/build.rs at line 84
- The target/release-lto directory is approximately 1.8G
- Local system has 20.1 GB free on /System/Volumes/Data
- An external 4TB volume (/Volumes/4TB) is available for CARGO_TARGET_DIR

## Concepts
- environment variables
- cargo target directory
- disk space management
- build.rs

## Files
- `crates/warpui/build.rs`

_Importance: 3 · Confidence: 1_
