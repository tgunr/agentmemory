---
type: CommandRun
title: Inspect build.rs Metal logic and LFS integrity
description: Debugging Metal shader compilation and LFS file consistency
resource: agentmemory://observation/obs_mxoqdq7p_59b20be46212
tags: ["Metal shader compilation", "Git LFS", "build.rs", "xcrun", "environment variable bypass", "commandrun"]
timestamp: 2026-12-15T13:22:05.941479+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The user is performing a diagnostic sweep of the build system. They are checking for accidental commits of local environment bypasses in the Metal shader compilation logic and verifying the integrity of an ONNX model file managed via Git LFS.

## Facts
- crates/warpui/build.rs uses an environment variable `WARP_LOCAL_SKIP_METAL` to skip Metal shader compilation on non-macOS machines.
- The build script uses `xcrun metal` and `xcrun metallib` to compile shaders, explicitly passing `-mmacosx-version-min` to prevent compatibility issues.
- Investigation includes verifying if `WARP_LOCAL_SKIP_METAL` was accidentally committed and checking the SHA256 of `crates/input_classifier/models/onnx/bert_tiny_v1.onnx` against its Git LFS blob.

## Concepts
- Metal shader compilation
- Git LFS
- build.rs
- xcrun
- environment variable bypass

## Files
- `crates/warpui/build.rs`
- `crates/input_classifier/models/onnx/bert_tiny_v1.onnx`

_Importance: 5 · Confidence: 1_
