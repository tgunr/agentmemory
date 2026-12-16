---
type: FileRead
title: Examine warpui build script
description: Inspecting Metal shader compilation and bindgen configuration in crates/warpui/build.rs
resource: agentmemory://observation/obs_mxoq86aq_8f5cea8bee02
tags: ["Rust build script", "Metal shaders", "bindgen", "macOS platform implementation", "shader compilation", "fileread"]
timestamp: 2026-12-15T13:17:46.850665+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The user examined the `build.rs` file for the `warpui` crate to understand how Metal shaders and bindings are managed on macOS. This reveals the build-time dependencies on Metal, AppKit, and the specific workarounds used for `bindgen` compatibility with newer Xcode versions.

## Facts
- The build script uses `bindgen` to generate Rust bindings for Metal shader types from `src/platform/mac/rendering/metal/shaders/shader_types.h`.
- It includes specific `clang_args` to suppress problematic AVX512 and AMX intrinsic headers that cause `bindgen` to panic.
- The script performs conditional compilation for macOS, including `bindgen_shader_types`, `compile_metal_shaders`, and `compile_objc_lib`.
- Metal shaders are compiled into `.air` files using `compile_metal_shaders`.

## Concepts
- Rust build script
- Metal shaders
- bindgen
- macOS platform implementation
- shader compilation

## Files
- `crates/warpui/build.rs`

_Importance: 5 · Confidence: 1_
